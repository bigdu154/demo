---
tags: [dynamo, ai-infra, network, infiniband, rdma]
---

# NVIDIA Dynamo를 쓰려면 InfiniBand가 꼭 필요할까?

[AI 인프라](../README.md) · [공부 목록](../../roadmap/README.md)

Dynamo(다이나모)를 쓴다는 사실만으로는 결정할 수 없다. 먼저 어떤 데이터가 노드 사이를 오가는지 확인한다. 예를 들어 프리필과 디코드를 서로 다른 노드에서 처리하면 앞 단계가 만든 KV 캐시를 다음 단계로 보내야 한다.

## 인프라 요청 전에 확인할 것

- [ ] 한 노드 안에서 처리하는가? 여러 노드라면 어느 단계에서 데이터를 주고받는가?
- [ ] 사용하는 버전과 전송 백엔드가 어떤 네트워크와 장치를 지원하는가?
- [ ] 목표 처리량과 지연 시간은 얼마인가? 현재 네트워크에서 측정한 결과가 있는가?

## 이어서 볼 글

- [InfiniBand와 RDMA의 관계](../../network/infiniband.md)
- [NVIDIA Dynamo 공식 문서](https://docs.nvidia.com/dynamo/)
