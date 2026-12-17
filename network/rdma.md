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

## P/D 사이의 RDMA 전송은 어떻게 진행될까?

1. [Kubernetes 장치 할당](../kubernetes/rdma.md) 후 양쪽 워커가 사용할 어댑터와 포트를 확인한다. InfiniBand(IB) 또는 RoCE 네트워크에서 상대 포트까지 연결돼야 한다.
2. 전송 라이브러리가 버퍼를 등록하고 상대와 연결 정보 및 필요한 메모리 접근 키를 교환한다. RDMA Read에서는 읽는 쪽이 가져오고 Write에서는 쓰는 쪽이 보낸다.
3. 어댑터가 데이터를 옮기고 완료를 알린다. 호스트 버퍼를 거치는 구성도 가능하다. GPU 메모리를 직접 등록할 수 있는지 따로 시험한다.

## 어느 단계부터 실패하는지 어떻게 구분할까?

같은 노드에서는 로컬 경로가 선택될 수 있다. 네트워크 자체를 검증하려면 가능할 때 서로 다른 노드의 시험 Pod를 사용한다. 아래는 실제 측정 전 점검 순서다.

```bash
# 양쪽 시험 컨테이너에서 실행
ls -l /dev/infiniband
rdma link show
ibv_devinfo
ulimit -l
```

| 관찰 | 다음 조치 |
|---|---|
| 명령이 없다 | 진단 도구가 포함된 승인된 이미지에서 동일한 장치 할당으로 확인한다. |
| 노드에는 있는데 Pod에 장치가 없다 | Device Plugin 리소스 요청, 할당 이벤트, uverbs 장치 노출과 접근 권한을 대조한다. |
| 포트가 DOWN이다 | [링크 장애 기록](../troubleshooting/infiniband-link-down.md)을 따라 물리 링크와 스위치를 확인한다. IB는 Subnet Manager, RoCE는 Ethernet 링크와 VLAN도 확인한다. |
| ACTIVE인데 연결 시간 초과 | 시험용 제어 주소와 포트가 도달 가능한지 확인한다. IB는 파티션, RoCE는 GID와 해당 인터페이스의 IP 및 MTU를 대조한다. |
| 메모리 등록 실패 | 잠긴 메모리 한도와 드라이버 오류를 확인한다. GPU 버퍼만 실패하면 DMA-BUF 또는 nvidia-peermem 지원과 GPU·NIC의 PCIe 배치를 확인한다. |

### 호스트 버퍼부터 GPU 버퍼까지

[perftest](https://github.com/linux-rdma/perftest)의 같은 버전을 양쪽에 준비한다. 예시는 양쪽 장치가 mlx5_0, 포트 1인 IB 시험이다. RoCE는 각 장치에 맞는 GID 인덱스를 확인해 필요하면 각 명령에 `-x 인덱스`를 추가한다. 시험 트래픽이 발생하므로 격리된 환경에서 실행한다.

```bash
# 수신 측에서 먼저 실행
ib_write_bw -d mlx5_0 -i 1 --report_gbits
```

```bash
# 송신 측에서 실행
SERVER=receiver.example  # 수신 측의 도달 가능한 주소로 교체
ib_write_bw -d mlx5_0 -i 1 --report_gbits "$SERVER"
```

1. 양쪽에서 대역폭 결과가 나오면 호스트 버퍼 RDMA가 동작한 것이다. 실패하면 위 표에서 먼저 원인을 좁힌다.
2. 양쪽에서 `ib_write_bw --help | grep -i cuda`로 지원 옵션을 확인한다. 지원 빌드라면 양쪽 명령의 주소 앞 옵션 영역에 `--use_cuda=0`을 추가해 다시 실행한다. 0은 각 컨테이너에서 보이는 시험 GPU 번호다. DMA-BUF 방식은 지원 버전에서 `--use_cuda_dmabuf`도 지정한다.
3. GPU 버퍼 시험이 성공하면 해당 장치 조합에서 직접 전송 가능성을 확인한 것이다. [실제 P/D 요청](../ai-infra/dynamo/prefill-decode.md)에서는 GPU 버퍼 구간의 RDMA 프로토콜, 직접 메모리 등록 기록, 해당 포트의 송수신 증가와 캐시 수신 완료를 대조한다. `rc_mlx5`만 보이면 호스트 버퍼 경유 여부는 미확인이다.

[InfiniBand](infiniband.md) · [링크 장애 사례](../troubleshooting/infiniband-link-down.md) · [NVIDIA GPUDirect RDMA](https://docs.nvidia.com/cuda/gpudirect-rdma/)
