# payment-service

Runs `nginx:1.27` as `payment-service` in the `development` namespace: 3 replicas on port 8080 behind a ClusterIP Service.

## Deploy

```bash
kubectl apply -f payment-service.yaml
```

## Check

```bash
kubectl -n development get pods
kubectl -n development rollout status deploy/payment-service
kubectl -n development get endpoints payment-service
kubectl -n development run tmp --rm -it --image=busybox --restart=Never -- wget -qO- -S http://payment-service:8080
```

## Remove

```bash
kubectl delete -f payment-service.yaml
```
