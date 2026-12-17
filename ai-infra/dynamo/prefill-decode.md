---
tags: [dynamo, vllm, nixl, ucx]
---

# DGD에서 P/D 역할과 KV 캐시 전송 경로를 어떻게 확인할까?

Dynamo Operator는 Kubernetes 사용자 정의 리소스(CR)인 DynamoGraphDeployment(DGD)를 읽고 서빙 구성요소를 관리한다. vLLM 런타임이 모델 가중치를 GPU에 올리고 추론한다. 배포에는 Operator와 CRD, GPU, 호환되는 이미지와 모델 접근 권한이 필요하다.

Prefill은 입력 토큰을 처리하며 각 층의 attention에 쓰이는 Key와 Value를 저장한다. Decode는 이 KV 캐시를 받아 앞 토큰의 K/V 계산을 반복하지 않고 다음 토큰을 생성한다. 양쪽 모델 리비전과 토크나이저를 일치시키고 캐시 dtype, 블록 배치와 병렬화 설정의 호환성을 확인한다.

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
