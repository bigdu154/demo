---
tags: [infiniband, rdma, dynamo, multus]
---

# 장치는 보이는데 왜 포트가 DOWN일까?

**미해결.** 사용자 관찰 당시 노드 allocatable과 Pod에서 [RDMA 리소스](../kubernetes/rdma.md)를 확인했다. NAD의 master는 `ib0`였고 Pod에 `net1`과 IP도 생겼다. 하지만 `mlx5_0`부터 `mlx5_5`까지 포트가 모두 DOWN이고 net1은 NO-CARRIER였다. Prefill에서 Decode로 보낸 ping도 시간 초과됐다.

이때 보는 링크는 HCA의 InfiniBand 링크다. 이 포트를 통한 RDMA는 링크 복구 전에는 기대하기 어렵다. 물리 고장 여부와 실제 추론 경로는 미확인이다.

## 인프라팀에 전달할 내용

> Dynamo 워커 Pod에서 mlx5 포트들이 DOWN이고 보조 인터페이스 net1이 NO-CARRIER입니다. net1을 통한 Pod 간 ping도 시간 초과됐습니다. 노드 직접 접속 권한이 없어 Pod에서만 확인했습니다. 해당 노드에서 ib0에 대응하는 HCA와 포트가 ACTIVE / LINK_UP인지 확인 부탁드립니다. 노드가 정상이라면 Pod에 할당한 장치와 Multus 연결 설정도 확인 부탁드립니다.

실제 관찰한 항목만 남긴다. 사내 요청에 조회 시각, 각 Pod와 NODE 이름, 아래 4단계 출력만 붙인다. 전체 YAML이나 내부 주소는 공개 저장소에 올리지 않는다.

## 1. Pod가 어느 노드에 있는지 찾기

아래 명령은 kubectl이 설정된 터미널에서 순서대로 실행한다. 예시 이름을 실제 값으로 바꾸고 Prefill과 Decode 각각 확인한다. `NS=...`는 이름을 저장하고 `"$NS"`는 그 값을 꺼내 쓴다.

```bash
NS=dynamo-system
kubectl get pods -n "$NS" -o wide
```

`get`은 Kubernetes에 등록된 정보를 조회한다. `-n`은 네임스페이스를 고르고 `-o wide`는 노드명 등 추가 열을 보여 준다. NAME과 NODE를 짝지어 적는다. 여기 보이는 Pod IP가 보조망 주소라고 가정하지 않는다.

## 2. 어떤 네트워크를 요청했고 어떤 이름으로 붙었나?

```bash
POD=example-prefill
kubectl get pod "$POD" -n "$NS" -o yaml
```

`-o yaml`은 상세 설정을 YAML로 출력한다. `metadata.annotations`에서 아래 두 키를 찾아 **같은 네트워크 이름**끼리 맞춘다. 아래는 필요한 부분만 남긴 예시다.

```yaml
k8s.v1.cni.cncf.io/networks: ib-network
k8s.v1.cni.cncf.io/network-status: |
  [{"name":"dynamo-system/ib-network","interface":"net1"}]
```

- `networks`는 Multus에 연결을 요청한 네트워크다. 목록이나 JSON 형태일 수도 있다.
- `network-status`는 Multus가 연결 결과로 기록한 목록이다. 해당 항목의 `interface`가 Pod 안에서 찾을 이름이고 `ips`가 있으면 보조망 주소를 볼 수 있다. 현재 링크 상태는 4단계에서 확인한다.
- `net1`은 이름만으로 IPoIB임을 알 수 없다. 목록이 없다면 `kubectl exec -n "$NS" "$POD" -- ip -br link`로 실제 이름을 나열하고 담당자에게 매핑을 확인한다.

## 3. 그 네트워크는 노드의 무엇을 쓰나?

NAD(NetworkAttachmentDefinition)는 보조 네트워크 설정을 담은 Kubernetes 리소스다. 위 예시의 `dynamo-system/ib-network`를 슬래시 앞의 네임스페이스와 뒤의 NAD 이름으로 나눈다. 요청에 별도 네임스페이스가 없으면 보통 Pod와 같다.

```bash
NAD_NS=dynamo-system
NAD=ib-network
kubectl get network-attachment-definitions.k8s.cni.cncf.io -n "$NAD_NS"
kubectl get network-attachment-definitions.k8s.cni.cncf.io "$NAD" -n "$NAD_NS" -o yaml
```

첫 조회는 목록, 두 번째는 해당 설정이다. `spec.config`의 JSON에서 아래 값을 찾는다. 여러 플러그인이 연결돼 있으면 `plugins` 배열도 본다.

| 예시 | 의미 |
|---|---|
| `"type": "ipoib"` | InfiniBand 위에서 IP 통신을 제공하는 플러그인 |
| `"master": "ib0"` | 노드에서 기반으로 삼도록 설정한 인터페이스 |
| `"ipam"` | IP 주소 할당 방식 |

따라서 이 예시에서는 **노드 쪽 설정은 ib0, Pod 안의 이름은 net1**이다. ib0가 어느 mlx5 포트인지는 숫자로 추측하지 않는다. `Forbidden`이면 NAD 조회 권한이 없으므로 이름과 함께 설정 확인을 요청한다.

## 4. Pod에서 현재 상태 확인하기

```bash
IFACE=net1
kubectl exec -n "$NS" "$POD" -- rdma link show
kubectl exec -n "$NS" "$POD" -- ip -d link show "$IFACE"
kubectl exec -n "$NS" "$POD" -- cat "/sys/class/net/$IFACE/carrier"
kubectl exec -n "$NS" "$POD" -- cat "/sys/class/net/$IFACE/operstate"
```

`exec`는 Pod의 컨테이너 안에서 `--` 뒤의 명령을 실행한다. 여러 컨테이너 중 선택하려면 `--` 앞에 `-c 컨테이너명`을 넣는다. 명령이 설치되지 않았거나 조회에 실패했다면 상태는 미확인이다.

| 조회 | 무엇을 읽나 | 정상 기대값 | 문제 단서 |
|---|---|---|---|
| `rdma link show` | HCA(InfiniBand 어댑터)의 포트 상태와 물리 상태 | ACTIVE, LINK_UP | DOWN이면 physical_state도 함께 기록 |
| `ip -d link show` | 인터페이스 상세 유형과 플래그 | link/infiniband, UP, LOWER_UP | UP과 NO-CARRIER가 함께 있으면 관리상 켰지만 하위 링크가 감지되지 않음 |
| `cat .../carrier` | 커널의 링크 감지 값 | 1 | 0 |
| `cat .../operstate` | 커널이 보고하는 동작 상태 | up | down |

**노드 권한이 없으면 여기까지로 확인 요청이 가능하다.** 포트 DOWN과 NO-CARRIER만으로 케이블 고장을 단정할 수 없다.

## 5. 선택 사항 — 보조망 IP 통신 확인

Prefill을 POD로 선택하고 PEER_IP는 Decode의 2단계 보조망 주소로 바꾼다. `-I`는 송신 인터페이스, `-c 3`은 세 번 전송한다는 뜻이다.

```bash
PEER_IP=192.0.2.2
kubectl exec -n "$NS" "$POD" -- ping -c 3 -I "$IFACE" "$PEER_IP"
```

ping만 실패하면 ICMP 정책과 라우팅도 확인한다. [IPoIB와 RDMA](../network/rdma.md)는 별도로 시험한다.

## 인프라 담당자용 — 같은 노드에서 같은 포트 대조

PLUGIN_NS와 PLUGIN은 설치 환경에 맞춘다. 두 노드라면 각각 해당 노드의 플러그인 Pod를 선택한다.

```bash
kubectl get pod -n "$PLUGIN_NS" -o wide
for cmd in "rdma link show" ibstat ibdev2netdev "ip -br link"; do
  kubectl exec -n "$PLUGIN_NS" "$PLUGIN" -- $cmd
done
```

- 도구와 장치 가시성을 먼저 확인한다. 플러그인에서도 같은 포트가 DOWN이면 인프라팀에 케이블, 스위치, HCA 포트, Subnet Manager와 ib0 매핑 확인을 요청한다.
- 플러그인에서는 정상이라면 NAD master, Multus 연결, VF(가상 기능), P_Key(파티션 키), 할당 장치를 비교한다.
- 복구 후 [UCX 전송 경로](../ai-infra/dynamo/prefill-decode.md)를 다시 판별한다.
