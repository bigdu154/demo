# 일하다 생긴 질문들

[공부 목록](roadmap/README.md) · [노트 양식](templates/note.md) · [작성 규칙](AGENTS.md)

바쁠 때는 공부 목록에 질문만 한 줄 적는다. 답을 찾으면 해당 분야에 노트를 쓰고 질문에서 바로 열 수 있게 연결한다.

## 지금 보는 주제

[NVIDIA Dynamo P/D 분리 실습](ai-infra/dynamo/README.md) → [InfiniBand란 무엇인가?](network/infiniband.md)

## 분야별 목차

| 분야 | 다룰 내용 |
| --- | --- |
| [AI 인프라](ai-infra/README.md) | 분산 추론, 모델 서빙, GPU 통신 |
| [네트워크](network/README.md) | DNS, TCP, HTTP, TLS, RDMA |
| [운영체제](os/README.md) | 프로세스, 스레드, 메모리, 파일 시스템 |
| [Docker](docker/README.md) | 이미지, 격리, 볼륨, 네트워크 |
| [Kubernetes](kubernetes/README.md) | Pod, Service, 배포, 장치 할당 |
| [하드웨어](hardware/README.md) | GPU, PCIe, NVLink |
| [데이터베이스](database/README.md) | 실행 계획, 인덱스, 트랜잭션, 락 |
| [프로그래밍 언어](languages/README.md) | 언어별 문법, 런타임, 표준 라이브러리 |
| [프레임워크](frameworks/README.md) | Spring, 요청 처리, 의존성 주입 |
| [알고리즘](algorithms/README.md) | 탐색, 정렬, 동적 계획법 |
| [자료구조](data-structures/README.md) | 해시 테이블, 트리, 그래프 |
| [아키텍처](architecture/README.md) | 설계 결정, 분산 시스템, 장애 대응 |
| [DevOps](devops/README.md) | CI/CD, 모니터링, 배포 자동화 |
| [문제 해결](troubleshooting/README.md) | 증상, 재현 조건, 원인, 해결과 검증 |

## 검색

GitHub 검색창에 아래처럼 입력하고 Code 탭을 연다.

- [인피니밴드 관련 글](https://github.com/search?q=repo%3Abigdu154%2Fdemo+InfiniBand&type=code) — `repo:bigdu154/demo InfiniBand`
- AI 인프라 안에서만 찾기 — `repo:bigdu154/demo path:ai-infra/ RDMA`
- 태그 줄에서 찾기 — `repo:bigdu154/demo /tags:.*dynamo/`

로컬에서는 `git grep -inE '인피니밴드|InfiniBand' -- '*.md'`로 찾는다.
