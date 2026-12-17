---
tags: [dynamo, ai-infra, network, infiniband, rdma]
---

# NVIDIA Dynamo를 쓰려면 InfiniBand가 꼭 필요할까?

[AI 인프라](../README.md) · [공부 목록](../../roadmap/README.md)

Dynamo(다이나모)를 쓴다는 사실만으로는 결정할 수 없다. 먼저 어떤 데이터가 노드 사이를 오가는지 확인한다. 예를 들어 프리필과 디코드를 서로 다른 노드에서 처리하면 앞 단계가 만든 KV 캐시를 다음 단계로 보내야 한다.

## P/D 분리 실습 기록

아래는 실습 당시 관찰한 내용이다. 현재 클러스터 상태와 설치 버전은 다시 확인해야 한다.

> DGD로 Prefill과 Decode를 분리해 배포했다. 각 워커의 역할 설정과 기본 추론 응답을 확인했다. RDMA 장치는 보이지만 InfiniBand 포트가 DOWN이고 IPoIB 인터페이스가 NO-CARRIER여서 RDMA 전송은 확인하지 못했다. 성능 비교는 아직 진행하지 않았다.

| 단계 | 확인한 범위와 남은 일 |
|---|---|
| [배포와 KV 캐시](prefill-decode.md) | Operator 설치, vLLM 준비, 역할별 설정 확인. 동일 요청의 캐시 수신과 실제 UCX 경로 확인 필요 |
| [인프라 요청](../../kubernetes/rdma.md) | 양쪽 GPU limit 2, RDMA 리소스와 보조 인터페이스 확인 |
| [링크 장애](../../troubleshooting/infiniband-link-down.md) | 인프라팀과 노드 포트 상태 대조 후 IPoIB와 RDMA 각각 재시험 |
| [성능 검증](benchmark.md) | 통합형과 분리형 비교 후 전송 경로별 비교 및 병목 분석 |

## 인프라 요청 전에 확인할 것

- [ ] 한 노드 안에서 처리하는가? 여러 노드라면 어느 단계에서 데이터를 주고받는가?
- [ ] 사용하는 버전과 전송 백엔드가 어떤 네트워크와 장치를 지원하는가?
- [ ] 목표 처리량과 지연 시간은 얼마인가? 현재 네트워크에서 측정한 결과가 있는가?

## 이어서 볼 글

- [InfiniBand와 RDMA의 관계](../../network/infiniband.md)
- [NVIDIA Dynamo 공식 문서](https://docs.nvidia.com/dynamo/)
