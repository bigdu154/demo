---
tags: [kubernetes, k9s, vllm]
---

# K9s의 CPU 2229와 top의 200%는 어떻게 읽을까?

K9s CPU 열이 밀리코어 단위라면 2229m은 평균 2.229 CPU다. Linux top의 기본 코어별 표시로는 222.9%에 해당한다. 측정 구간과 프로세스 합산 범위가 다르면 값도 다르다.

- CPU request가 4라면 %CPU/R은 약 55.7%다. request는 스케줄링과 경합 시 CPU 배분의 기준이다.
- %CPU/L은 사용량을 limit으로 나눈 비율이다. CPU 한도에 걸리면 throttling이 생길 수 있다. RESTARTS는 재시작 횟수다.

```bash
kubectl get pod "$POD" -n "$NS" -o json |
  jq '.spec.containers[] | {name, requests: .resources.requests, limits: .resources.limits}'
kubectl top pod "$POD" -n "$NS" --containers
```

vLLM 유휴 사용량은 EngineCore 폴링과 여러 워커가 원인일 수 있다. 프로세스별로 측정해 확인한다. 모델 크기와 tensor parallel(TP), 토큰 길이, 동시성별로 부하를 걸어 CPU와 메모리 여유를 정한다. GPU 메모리는 가중치, KV 캐시와 런타임 오버헤드를 합산한다.

[성능 비교](../ai-infra/dynamo/benchmark.md) · [Kubernetes 리소스](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
