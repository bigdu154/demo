---
tags: [infiniband, rdma, dynamo, multus]
---

# 장치는 보이는데 왜 포트가 DOWN일까?

**미해결.** 사용자 관찰 당시 노드 allocatable과 Pod에서 [RDMA 리소스](../kubernetes/rdma.md)를 확인했다. NAD의 master는 `ib0`였고 Pod에 `net1`과 IP도 생겼다. 하지만 `mlx5_0`부터 `mlx5_5`까지 포트가 모두 DOWN이고 net1은 NO-CARRIER였다. Prefill에서 Decode로 보낸 ping도 시간 초과됐다.

이때 보는 링크는 HCA의 InfiniBand 링크다. 이 포트를 통한 RDMA는 링크 복구 전에는 기대하기 어렵다. 물리 고장 여부와 실제 추론 경로는 미확인이다.

## 양쪽 워커에서 재확인

NS와 PREFILL, DECODE는 대상 네임스페이스와 Pod 이름, PEER_IP는 Decode의 net1 주소로 지정한다. 아래는 조회와 통신 확인용이다.

```bash
for pod in "$PREFILL" "$DECODE"; do
  kubectl get pod -n "$NS" "$pod" -o wide
  kubectl exec -n "$NS" "$pod" -- rdma link show
  kubectl exec -n "$NS" "$pod" -- ip link show net1
  kubectl exec -n "$NS" "$pod" -- cat /sys/class/net/net1/carrier
  kubectl exec -n "$NS" "$pod" -- cat /sys/class/net/net1/operstate
done
kubectl exec -n "$NS" "$PREFILL" -- ping -c 3 -I net1 "$PEER_IP"
```

대상 포트의 `ACTIVE / LINK_UP`, net1의 `UP,LOWER_UP`, carrier 1과 operstate up을 기대한다. ping만 실패하면 ICMP 정책과 라우팅도 확인한다. [IPoIB와 RDMA](../network/rdma.md)는 별도로 시험한다.

## 같은 노드에서 같은 포트 대조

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

> Pod 안에서 RDMA 장치는 보이지만 모든 대상 포트가 DOWN이고 net1은 NO-CARRIER입니다. Pod 간 ping도 시간 초과됩니다. 노드와 InfiniBand 구간의 링크 상태와 장치 매핑 확인을 부탁드립니다.
