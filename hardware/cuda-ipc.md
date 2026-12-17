---
tags: [hardware, cuda-ipc, nvlink]
---

# 같은 노드에서 CUDA IPC를 쓰면 NVLink를 탈까?

CUDA IPC(Inter-Process Communication)는 프로세스 간 GPU 메모리 핸들 공유 방식이다. NVLink는 GPU 간 물리 연결이다. GPU 쌍과 피어 접근 지원에 따라 NVLink 또는 PCIe 경로를 쓸 수 있다.

두 Pod의 노드와 GPU UUID를 확인하고 노드의 `nvidia-smi topo -m`에 대응시킨다. `NV#`는 결합된 NVLink 수, `PIX/PXB`는 PCIe 브리지, `PHB/SYS`는 호스트 브리지 또는 NUMA 노드 간 경로다. 실제 사용은 [전송 기록](../ai-infra/dynamo/prefill-decode.md)과 함께 확인한다.

`hostIPC`는 호스트 IPC 네임스페이스 공유, `hostPID`는 호스트 프로세스 네임스페이스 공유다. `hostIPC: false`는 기본값이다. 해당 릴리스에서 Pod 간 핸들 교환에 필요한 PID 가시성과 권한을 확인한다. `hostPID`나 `privileged`를 공통 필수값으로 적용하지 않는다. 정책상 허용되지 않으면 해당 조건을 실험에서 제외한다.

[CUDA 문서](https://docs.nvidia.com/cuda/) · [노드 간 RDMA](../network/rdma.md)
