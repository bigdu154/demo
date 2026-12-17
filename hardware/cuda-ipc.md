---
tags: [hardware, cuda-ipc, nvlink]
---

# 같은 노드에서 CUDA IPC를 쓰면 NVLink를 탈까?

CUDA IPC(Inter-Process Communication)는 프로세스 간 GPU 메모리 핸들 공유 방식이다. NVLink는 GPU 간 물리 연결이다. GPU 쌍과 피어 접근 지원에 따라 NVLink 또는 PCIe 경로를 쓸 수 있다.

두 Pod의 노드와 GPU UUID를 확인하고 노드의 `nvidia-smi topo -m`에 대응시킨다. `NV#`는 결합된 NVLink 수, `PIX/PXB`는 PCIe 브리지, `PHB/SYS`는 호스트 브리지 또는 NUMA 노드 간 경로다. 실제 사용은 [전송 기록](../ai-infra/dynamo/prefill-decode.md)과 함께 확인한다.

`hostIPC`는 호스트 IPC 네임스페이스 공유, `hostPID`는 호스트 프로세스 네임스페이스 공유다. `hostIPC: false`는 기본값이다. 해당 릴리스에서 Pod 간 핸들 교환에 필요한 PID 가시성과 권한을 확인한다. `hostPID`나 `privileged`를 공통 필수값으로 적용하지 않는다. 정책상 허용되지 않으면 해당 조건을 실험에서 제외한다.

## P와 D가 서로 다른 Pod라면 어떻게 진행될까?

1. Prefill(P) 워커가 GPU에 KV 캐시를 만든다. Decode(D) 워커는 같은 노드의 별도 프로세스다. 한 프로세스의 GPU 포인터 값만 전달해서는 상대가 사용할 수 없다.
2. [NIXL과 UCX](../ai-infra/dynamo/prefill-decode.md)가 CUDA IPC를 선택하면 공유 가능한 메모리 핸들을 교환한다. 상대 프로세스가 이를 열어 자기 주소 공간에 매핑한다.
3. 복사에 참여하는 GPU가 피어 접근을 지원하면 GPU 사이에서 데이터를 옮길 수 있다. 전송 완료를 동기화한 뒤 D가 캐시를 사용한다. 전송 중 원본 할당이 해제되면 안 된다.

## 어디서 막혔는지 어떻게 찾을까?

[공통 점검](../ai-infra/dynamo/prefill-decode.md)에서 NODE 열이 같은지 확인한다. 두 Pod에서 모두 GPU 0으로 보여도 실제 장치는 다를 수 있다. 노드에서 다음 결과를 받아 UUID와 인덱스를 연결한다.

```bash
nvidia-smi --query-gpu=index,uuid --format=csv
nvidia-smi topo -m
nvidia-smi nvlink -s
nvidia-smi topo -p2p r
nvidia-smi topo -p2p w
```

| 증상 | 다음 확인과 조치 |
|---|---|
| GPU가 매번 달라진다 | 8개 GPU 사이의 28쌍이 모두 NV18이면 어느 두 물리 GPU를 골라도 NVLink 경로가 있다. 일부만 NV18이면 이번 P와 D의 UUID를 대조한다. |
| NV18인데 피어 읽기나 쓰기가 안 된다 | 해당 쌍의 r/w 표와 범례를 본다. 명령 미지원 시 같은 할당 조건에서 CUDA 피어 접근 시험을 요청한다. MIG 분할, 가상 GPU, 드라이버 지원 범위를 확인한다. |
| 핸들 열기 실패 또는 invalid resource handle | 워커 재시작과 메모리 해제 시각, GPU 가시성, 컨테이너 격리와 버전 호환성을 확인한다. 두 워커를 새로 시작한 시험에서 핸들을 다시 교환한다. |
| TCP만 보인다 | 먼저 양쪽이 같은 노드인지, UCX가 같은 호스트로 인식하는지, 전송 후보에서 cuda_ipc가 빠졌는지 확인한다. 제어 연결의 TCP는 정상일 수 있다. |
| cuda_ipc가 보이는데 느리다 | 초기화 목록과 실제 GPU 버퍼 크기의 프로토콜을 구분한다. 같은 입력 길이로 반복하고 모델 병렬 통신과 대기 시간을 분리한다. |

**판정 예시** — 새 요청에서 D의 수신 완료와 해당 GPU 버퍼 구간의 `cuda_ipc` 선택이 일치하면 IPC 사용 근거가 된다. NVLink까지 확인하려면 유휴 시점과 요청 구간의 GPU별 NVLink 송수신량을 비교한다. DCGM의 `DCGM_FI_PROF_NVLINK_TX_BYTES`, `DCGM_FI_PROF_NVLINK_RX_BYTES`가 제공되면 활용한다. 다른 통신이 섞이면 카운터만으로 KV 경로를 확정하지 않는다.

[CUDA 문서](https://docs.nvidia.com/cuda/) · [노드 간 RDMA](../network/rdma.md)
