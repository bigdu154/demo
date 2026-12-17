---
tags: [network, infiniband, rdma, ai-infra]
---

# InfiniBand란 무엇인가?

[네트워크](README.md) · [공부 목록](../roadmap/README.md)

InfiniBand(인피니밴드)는 서버 사이에서 데이터를 낮은 지연 시간과 높은 대역폭으로 전송하기 위한 네트워크 기술이다.

## RDMA와 어떤 관계일까?

RDMA는 한 서버가 다른 서버의 허용된 메모리 영역에 직접 데이터를 읽거나 쓰는 방식이다. InfiniBand는 RDMA를 지원한다. 이더넷에서도 RoCE를 통해 RDMA를 쓸 수 있으므로 요구사항에 RDMA라고만 적혀 있다면 어떤 네트워크를 지원하는지 따로 확인한다.

## 어디에 쓰일까?

- [IPoIB와 GPUDirect RDMA 비교](rdma.md)

- [NVIDIA Dynamo에서 노드 간 전송이 필요한 경우](../ai-infra/dynamo/README.md)
- [Linux 커널의 InfiniBand 및 RDMA 문서](https://docs.kernel.org/infiniband/index.html)
