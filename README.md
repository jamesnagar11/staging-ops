# CodeSaga staging

Use this repository to trace a staging deployment from its public routes to the workers handling submissions.

| Symptom | Inspect first | Follow up |
| --- | --- | --- |
| UI does not load | [Ingress rules](staging/codesaga/ingress/manifest.yaml) | [Client](staging/codesaga/client/manifest.yaml) |
| Live updates stall | [WebSocket workload](staging/codesaga/ws/manifest.yaml) | [Monitoring](staging/codesaga/prometheus/monitor.yaml) |
| Execution queue grows | [Execution engine](staging/codesaga/execution-engine/manifest.yaml) | [Engine scaling](staging/codesaga/keda/engine.yaml) |
| Bulk jobs fall behind | [Bulk master](staging/codesaga/bulk-master/manifest.yaml) and [executor](staging/codesaga/bulk-executor/manifest.yaml) | [Bulk scaling](staging/codesaga/keda/bulk.yaml) |

## Read-only checks

Confirm the cluster context and set `NS` to the staging namespace before inspecting resources.

```sh
kubectl config current-context
kubectl -n "${NS:?Set NS first}" get deploy,svc,ingress
kubectl -n "${NS:?Set NS first}" get scaledobjects,hpa
```

Compare each scaling target with the actual deployment name. If replicas are available but requests fail, compare ingress backends with service ports and check EndpointSlices. Keep secret contents out of diagnostics.
