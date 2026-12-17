---
tags: [dynamo, vllm, nixl, ucx]
---

# DGD에서 P/D 역할과 KV 캐시 전송 경로를 어떻게 확인할까?

Dynamo Operator는 Kubernetes 사용자 정의 리소스(CR)인 DynamoGraphDeployment(DGD)를 읽고 서빙 구성요소를 관리한다. vLLM 런타임이 모델 가중치를 GPU에 올리고 추론한다. 배포에는 Operator와 CRD, GPU, 호환되는 이미지와 모델 접근 권한이 필요하다.

Prefill은 입력 토큰을 처리하며 각 층의 attention에 쓰이는 Key와 Value를 저장한다. Decode는 이 KV 캐시를 받아 앞 토큰의 K/V 계산을 반복하지 않고 다음 토큰을 생성한다. 양쪽 모델 리비전과 토크나이저를 일치시키고 캐시 dtype, 블록 배치와 병렬화 설정의 호환성을 확인한다.

## 어떤 부품과 프로그램이 관여할까?

같은 노드의 두 Pod라면 먼저 [CUDA IPC 점검](../../hardware/cuda-ipc.md)을 따라간다. 다른 노드의 GPU로 보내거나 네트워크 경로를 별도 시험할 때는 [RDMA 점검](../../network/rdma.md)을 따라간다. [InfiniBand 포트 DOWN](../../troubleshooting/infiniband-link-down.md)은 같은 노드의 NVLink 상태와 독립적으로 진단한다.

| 구분 | 이름 | 맡은 일 |
|---|---|---|
| 물리 장치 | GPU, NVSwitch, 네트워크 카드(NIC) | 각각 연산과 캐시 저장, GPU 간 연결, 네트워크 전송을 담당한다. pGPU는 물리 GPU를 뜻한다. |
| 연결 기술 | NVLink, PCI Express(PCIe) | 장치 사이에서 데이터가 이동할 수 있는 물리 경로를 제공한다. |
| 배포 설정 | Kubernetes 노드, Pod, GPU 매핑 | 노드는 실행 서버이고 Pod는 컨테이너 실행 단위다. 매핑은 각 워커에 어느 GPU가 보이는지 결정한다. |
| 추론 소프트웨어 | Dynamo, vLLM, NixlConnector | Dynamo가 요청을 워커에 배분하고 vLLM이 추론한다. 커넥터가 캐시 전송을 요청한다. |
| 전송 라이브러리 | NVIDIA Inference Xfer Library(NIXL), Unified Communication X(UCX) | NIXL이 전송을 관리한다. UCX 백엔드를 쓰면 UCX가 버퍼와 상대 장치에 맞춰 전송 방법을 고른다. |
| GPU 접근 기능 | CUDA IPC, Peer-to-Peer(P2P) | IPC로 다른 프로세스의 할당 영역을 열고, 지원되는 GPU 쌍에서는 피어 메모리에 직접 접근할 수 있다. |
| 집단 통신 라이브러리 | NVIDIA Collective Communications Library(NCCL) | 모델 병렬 연산에도 GPU 통신을 쓴다. NCCL 트래픽이 KV 전송 측정에 섞일 수 있다. |

## 두 경로를 시험하기 전에 무엇을 기록할까?

아래는 Linux에서 NIXL의 UCX 백엔드를 사용하는 경우의 진단 절차다. 실제 배포 버전과 전송 결과는 미확인이다. 아래 변수에 실제 이름을 넣는다. 컨테이너가 여러 개면 `kubectl exec`에 `-c 워커컨테이너명`을 추가한다.

```bash
# kubectl을 쓰는 터미널
NS=example
PREFILL=p-example
DECODE=d-example
kubectl get pods -n "$NS" "$PREFILL" "$DECODE" -o wide
for pod in "$PREFILL" "$DECODE"; do
  kubectl exec -n "$NS" "$pod" -- nvidia-smi --query-gpu=uuid,name --format=csv
done
```

```bash
# 각 워커 컨테이너 안
python -m pip list | grep -Ei 'vllm|nixl|ucx|dynamo'
env | grep -E '^UCX_(TLS|NET_DEVICES|PROTO_INFO|LOG_LEVEL)='
ucx_info -v
ucx_info -d | grep -Ei 'Transport:|Device:'
```

- `ucx_info`가 없으면 워커 PID를 확인해 아래처럼 조사한다. PID는 프로세스 번호다. 특히 hostPID 사용 시 전체 노드의 다른 프로세스가 섞이지 않게 한다.
- `UCX_TLS`가 셸에 없으면 워커 설정과 시작 로그를 확인한다. 기본 자동 선택을 유지한 채 첫 시험을 한다. 라이브러리 로드와 실제 전송은 따로 기록한다.

```bash
ps -eo pid,comm
PID=1234  # 실제 워커 PID로 교체
grep -E 'libucp|libuct_cuda|libnixl' "/proc/$PID/maps" | awk '{print $NF}' | sort -u
tr '\0' '\n' < "/proc/$PID/environ" | grep -E '^UCX_(TLS|NET_DEVICES)='
```

시험 배포에서 양쪽 워커의 기존 `env` 목록에 다음 항목을 병합한다. DGD로 관리하면 원본 워커 템플릿을 수정한다. 재기동 후 노드와 GPU UUID를 다시 확인한다.

```yaml
- name: UCX_LOG_LEVEL
  value: "info"
- name: UCX_PROTO_INFO
  value: "y"
```

아래 절차로 요청을 추적한 뒤 진단 변수는 원래대로 되돌린다. 로그가 없으면 워커 컨테이너, UCX 백엔드 사용 여부, 해당 버전의 프로토콜 출력 지원부터 확인한다. 증거가 부족하면 경로를 미확인으로 남긴다.

## 이번 배포에서 관찰한 값

| 항목 | Prefill | Decode |
|---|---|---|
| type | prefill | decode |
| `--disaggregation-mode` | prefill | decode |
| kv_connector | NixlConnector | NixlConnector |
| kv_role | kv_producer | kv_consumer |
| GPU limit | 2 | 2 |

Prefill 인자는 `--kv-transfer-config '{"kv_connector":"NixlConnector","kv_role":"kv_producer"}'`였다. 설치 버전은 미기록이다. 재사용 전 이미지 digest와 Dynamo·vLLM·NIXL·UCX 버전을 기록하고 해당 릴리스의 옵션과 지원 역할을 확인한다.

```bash
# NS, PREFILL, DECODE에 네임스페이스와 두 Pod 이름 지정
for pod in "$PREFILL" "$DECODE"; do
  kubectl get pod "$pod" -n "$NS" -o jsonpath='{range .spec.containers[*]}{.name}{" gpu="}{.resources.limits.nvidia\.com/gpu}{"\n"}{end}'
done
```

GPU 한도만으로 역할이나 tensor parallel 크기를 알 수 없다. 역할 설정과 정상 응답은 확인했다. 실제 데이터 이동은 따로 확인한다.

## NixlConnector를 쓰면 RDMA가 강제될까?

커넥터가 캐시 송수신을 NIXL 전송 계층에 연결한다. UCX 백엔드를 쓰면 장치, 메모리 종류, 전송 크기와 설정에 따라 프로토콜이 달라진다. RDMA를 쓸 수 없을 때 TCP가 선택될 수도 있고 전송에 실패할 수도 있다.

1. 양쪽 노드 배치와 `ucx_info -d`의 전송 후보를 기록한다. 시험 환경에서 워커 시작 전 `UCX_PROTO_INFO=y`를 지정한다. 출력은 버전과 프로토콜 설정에 따라 달라진다.
2. 새 프롬프트를 보내고 요청 ID나 시간대로 양쪽 캐시 제공과 수신 완료 기록을 맞춘다.

```bash
for pod in "$DECODE" "$PREFILL"; do
  kubectl logs -n "$NS" "$pod" --all-containers --since=5m |
    grep -Ei 'ucx|nixl|rc_mlx5|tcp/|cuda_ipc'
done
```

3. `rc_mlx5`는 RDMA 계열, `tcp/`는 TCP, `cuda_ipc`는 [CUDA IPC](../../hardware/cuda-ipc.md)의 단서다. 초기화나 제어 메시지도 섞인다. 해당 크기의 GPU 버퍼에 선택된 프로토콜과 전송 바이트, 장치 카운터 변화를 함께 대조한다.

[실험](benchmark.md)에서는 `UCX_TLS`로 전송 후보, `UCX_NET_DEVICES`로 장치를 제한할 수 있다. GPU 메모리 처리나 연결 초기화에 필요한 전송을 제외하면 실패할 수 있어 매번 경로를 재검증한다.

[사례 목차](README.md) · [vLLM](https://docs.vllm.ai/en/latest/features/disagg_prefill/) · [NIXL](https://github.com/ai-dynamo/nixl) · [UCX FAQ](https://openucx.readthedocs.io/en/master/faq.html)
