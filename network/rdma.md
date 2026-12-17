---
tags: [network, rdma, ipoib]
---

# IPoIB ping이 되면 GPUDirect RDMA도 될까?

ping은 IP 통신을 검사한다. RDMA와 GPU 메모리 직접 접근은 따로 검증한다.

| 기술 | 기능 | 확인할 증거 |
|---|---|---|
| IP over InfiniBand(IPoIB) | IB 위에서 IP 패킷 전달 | 인터페이스, 라우팅, 상대 IP 응답 |
| Remote Direct Memory Access(RDMA) | 어댑터가 등록된 메모리에 접근해 CPU 복사 부담을 줄임 | 양쪽에서 호환되는 RDMA 전송 시험 |
| GPUDirect RDMA | NIC가 GPU 메모리와 직접 데이터 교환 | GPU 버퍼 시험에서 호스트 메모리 경유 없이 전송된 증거 |

InfiniBand의 Host Channel Adapter(HCA)는 네트워크 장치다. 이더넷에서도 RoCE(RDMA over Converged Ethernet) 지원 장비와 구성을 쓰면 RDMA가 가능하다. GPUDirect에는 PCIe 배치, 드라이버와 DMA-BUF 또는 지원되는 피어 메모리 모듈도 확인한다.

[InfiniBand](infiniband.md) · [링크 장애 사례](../troubleshooting/infiniband-link-down.md) · [NVIDIA GPUDirect RDMA](https://docs.nvidia.com/cuda/gpudirect-rdma/)
