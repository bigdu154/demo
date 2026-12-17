# 공부 목록

[전체 목차](../README.md)

## 지금 보는 질문

- [ ] [NVIDIA Dynamo를 쓰려면 InfiniBand가 꼭 필요할까?](../ai-infra/dynamo/README.md)
- [ ] [인피니밴드는 어떤 네트워크일까?](../network/infiniband.md)
- [ ] [RDMA와 GPUDirect RDMA는 어떤 차이가 있을까?](../network/rdma.md)

## Dynamo 실습 진행 기록

- [x] [Operator 설치, vLLM 준비, DGD 역할 설정과 추론 정상 응답 확인](../ai-infra/dynamo/prefill-decode.md)
- [x] [RDMA 장치와 보조 인터페이스 노출 확인](../kubernetes/rdma.md)
- [ ] [포트 DOWN 원인 확인과 링크 복구, IPoIB 및 RDMA 재검증](../troubleshooting/infiniband-link-down.md)
- [ ] [요청별 KV 캐시 수신과 UCX 프로토콜 확인](../ai-infra/dynamo/prefill-decode.md)
- [ ] [동일 노드 CUDA IPC와 NVLink 경로 확인](../hardware/cuda-ipc.md)
- [ ] [K9s CPU 사용량과 리소스 설정 대조](../kubernetes/k9s-metrics.md)
- [ ] [통합형과 P/D, TCP와 RDMA 비교 후 Nsight 분석](../ai-infra/dynamo/benchmark.md)

## 다음에 볼 것

- [ ] 연결 타임아웃과 읽기 타임아웃은 각각 언제 발생할까?
- [ ] 메모리가 남아 있는데도 프로세스가 OOM으로 종료될 수 있을까?
- [ ] Docker 컨테이너 안에서 localhost는 어디를 가리킬까?
- [ ] Kubernetes에서 Pod가 Running인데 왜 요청을 받지 못할까?
- [ ] 인덱스가 있는데도 DB가 테이블 전체를 읽는 이유는 뭘까?
- [ ] Java에서 HashMap의 키를 넣은 뒤 변경하면 왜 조회가 실패할까?
- [ ] 해시 충돌이 많아지면 탐색 시간은 어떻게 달라질까?
