образ
```
docker pull ghcr.io/yandex-practicum/scaletestapp:sha256-eff20ae3ae2d596375f9ed6d612a78d149a35a66cd2907ea90d7175ca918c993.sig
```

```
minikube start
```

```
minikube addons enable metrics-server 
```

```
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

helm repo update

helm install prometheus prometheus-community/kube-prometheus-stack -n monitoring --create-namespace

helm install prometheus-adapter prometheus-community/prometheus-adapter -f ./Task2/prometheus-adapter-values.yaml
```



```
kubectl apply -f ./Task2/task2.yaml
```

```
kubectl get hpa
```

```
minikube service task2-service --url
```

```
locust -f ./Task2/
```

```
minikube dashboard
```

```
kubectl port-forward -n monitoring svc/prometheus-kube-prometheus-prometheus 9090:9090
```

проверочный query
```
up{job=~".*task2.*"}
```