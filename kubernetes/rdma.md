---
tags: [kubernetes, rdma, multus]
---

# RDMA 장치와 보조 인터페이스는 어떻게 할당할까?

Device Plugin은 노드 장치를 Kubernetes 리소스로 노출해 컨테이너에 할당한다. Multus CNI는 NetworkAttachmentDefinition(NAD)에 따라 Pod에 추가 네트워크를 연결한다. 장치 할당, IP 할당, 링크 활성화는 각각 확인한다.

## 인프라 요청 예시

> Prefill과 Decode 사이에서 대용량 KV 캐시를 전달합니다. TCP 대비 전송 지연과 CPU 사용량을 비교하려고 합니다. 대상 GPU 노드의 RDMA 지원 여부와 Pod에 할당할 리소스명, HCA와 포트, 인터페이스, GPUDirect 지원 여부, 필요한 권한과 환경변수를 알려 주세요.

구매 전 기존 NIC/HCA, InfiniBand 또는 RoCE 패브릭, 물리 링크, 호스트 드라이버, Device Plugin과 노드 allocatable을 확인한다. IP 보조망이 필요하면 NAD의 master와 실제 포트도 대조한다.

## DGD 워커 컨테이너 설정 조각

```yaml
resources:
  requests:
    rdma/rdma_shared_device_a: "1"
  limits:
    nvidia.com/gpu: "2"
    rdma/rdma_shared_device_a: "1"
```

사례의 리소스명은 클러스터별로 다르다. 공유 리소스 1단위가 물리 카드 독점을 의미하지 않는다. 메모리 잠금이 필요하면 memlock 한도와 보안 정책을 확인한 뒤에만 `securityContext.capabilities.add: [IPC_LOCK]`을 검토한다.

[장애 진단](../troubleshooting/infiniband-link-down.md) · [Kubernetes Device Plugin](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/) · [Multus](https://github.com/k8snetworkplumbingwg/multus-cni)
