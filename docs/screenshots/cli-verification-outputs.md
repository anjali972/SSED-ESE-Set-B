# CLI Verification Evidence â€” SSED ESE Set B

Captured live from Docker, Minikube Kubernetes cluster, MySQL, Prometheus, and Grafana.

## 1. Docker Images Built

```powershell
PS> docker images anjaligurjar/food-ordering-*
IMAGE                                        ID             DISK USAGE   CONTENT SIZE   EXTRA
anjaligurjar/food-ordering-backend:latest    68d88500a581        376MB          123MB        
anjaligurjar/food-ordering-frontend:latest   1dc2c9952d1f       73.9MB           21MB
```

## 2. Docker Hub Registry Verification

```powershell
PS> docker manifest inspect anjaligurjar/food-ordering-{frontend,backend}:latest

   "mediaType": "application/vnd.oci.image.index.v1+json",
         "mediaType": "application/vnd.oci.image.manifest.v1+json",
         "digest": "sha256:d75ffb6fcb1372a6f8863b29a5b265cf4297bfc3a0077a3db04fa1d4047c0b6f",
         "mediaType": "application/vnd.oci.image.manifest.v1+json",




   "mediaType": "application/vnd.oci.image.index.v1+json",
         "mediaType": "application/vnd.oci.image.manifest.v1+json",
         "digest": "sha256:b2f2b0c1f6b39673fe0901124a6a705208d844c174561b3cd05bddc0d021169e",
         "mediaType": "application/vnd.oci.image.manifest.v1+json",
```

## 3. Kubernetes Namespaces

```powershell
PS> kubectl get namespaces
NAME              STATUS   AGE
default           Active   11h
food-ordering     Active   29m
kube-node-lease   Active   11h
kube-public       Active   11h
kube-system       Active   11h
monitoring        Active   29m
```

## 4. Kubernetes Pods Running

```powershell
PS> kubectl get pods -n food-ordering -o wide; kubectl get pods -n monitoring -o wide
NAME                        READY   STATUS    RESTARTS   AGE   IP            NODE       NOMINATED NODE   READINESS GATES
backend-57d4876794-l5tpb    1/1     Running   0          17m   10.244.0.71   minikube   <none>           <none>
frontend-6b58d4597c-c88hb   1/1     Running   0          17m   10.244.0.72   minikube   <none>           <none>
mysql-85f7c6968b-6w6b4      1/1     Running   0          16m   10.244.0.73   minikube   <none>           <none>

NAME                                  READY   STATUS    RESTARTS   AGE   IP            NODE       NOMINATED NODE   READINESS GATES
grafana-6889b9f4cd-4vmc8              1/1     Running   0          29m   10.244.0.67   minikube   <none>           <none>
kube-state-metrics-6b8f6c6bb8-qc7nx   1/1     Running   0          29m   10.244.0.66   minikube   <none>           <none>
prometheus-5ccf475cff-j8w2t           1/1     Running   0          29m   10.244.0.64   minikube   <none>           <none>
```

## 5. Kubernetes Deployments

```powershell
PS> kubectl get deployments -n food-ordering
NAME       READY   UP-TO-DATE   AVAILABLE   AGE
backend    1/1     1            1           25m
frontend   1/1     1            1           28m
mysql      1/1     1            1           29m
```

## 6. Kubernetes Services

```powershell
PS> kubectl get services -n food-ordering; kubectl get services -n monitoring
NAME       TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
backend    ClusterIP   10.107.165.236   <none>        8080/TCP       25m
frontend   NodePort    10.105.145.163   <none>        80:30088/TCP   25m
mysql      ClusterIP   10.100.72.83     <none>        3306/TCP       29m

NAME                 TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)          AGE
grafana              NodePort    10.105.34.139    <none>        3000:30300/TCP   29m
kube-state-metrics   ClusterIP   10.100.102.8     <none>        8080/TCP         29m
prometheus           NodePort    10.107.233.147   <none>        9090:30090/TCP   29m
```

## 7. MySQL PersistentVolumeClaim (Bound)

```powershell
PS> kubectl get pvc -n food-ordering
NAME        STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
mysql-pvc   Bound    pvc-054bfb01-d662-4429-a3e4-bd03040669a3   1Gi        RWO            standard       <unset>                 29m
```

## 8. Menu Retrieval API (/api/menu)

```powershell
PS> curl http://127.0.0.1:4200/api/menu
[{"id":1,"name":"Margherita Pizza","price":249},{"id":2,"name":"Veg Burger","price":129},{"id":3,"name":"Pasta Alfredo","price":199}]
```

## 9. Demo Order Submission (/api/orders)

```powershell
PS> curl -X POST http://127.0.0.1:4200/api/orders -H 'Content-Type: application/json' -d '{...}'
{"orderId":"FOOD-1797584134863","items":[{"id":1,"name":"Margherita Pizza","price":249}],"message":"Demo order received"}
```

## 10. Backend Health Endpoint (/health)

```powershell
PS> curl http://127.0.0.1:18080/health
{"database":"up","status":"ok"}
```

## 11. Spring Boot Actuator Prometheus Metrics (/actuator/prometheus)

```powershell
PS> curl http://127.0.0.1:18080/actuator/prometheus | grep http_server_requests_seconds
http_server_requests_seconds_bucket{error="none",exception="none",method="GET",outcome="SUCCESS",status="200",uri="/actuator/prometheus",le="0.001"} 0
http_server_requests_seconds_bucket{error="none",exception="none",method="GET",outcome="SUCCESS",status="200",uri="/actuator/prometheus",le="0.001048576"} 0
http_server_requests_seconds_bucket{error="none",exception="none",method="GET",outcome="SUCCESS",status="200",uri="/actuator/prometheus",le="0.001398101"} 0
http_server_requests_seconds_bucket{error="none",exception="none",method="GET",outcome="SUCCESS",status="200",uri="/actuator/prometheus",le="0.001747626"} 0
http_server_requests_seconds_bucket{error="none",exception="none",method="GET",outcome="SUCCESS",status="200",uri="/actuator/prometheus",le="0.002097151"} 0
http_server_requests_seconds_bucket{error="none",exception="none",method="GET",outcome="SUCCESS",status="200",uri="/actuator/prometheus",le="0.002446676"} 0
http_server_requests_seconds_bucket{error="none",exception="none",method="GET",outcome="SUCCESS",status="200",uri="/actuator/prometheus",le="0.002796201"} 0
http_server_requests_seconds_bucket{error="none",exception="none",method="GET",outcome="SUCCESS",status="200",uri="/actuator/prometheus",le="0.003145726"} 0
http_server_requests_seconds_bucket{error="none",exception="none",method="GET",outcome="SUCCESS",status="200",uri="/actuator/prometheus",le="0.003495251"} 0
http_server_requests_seconds_bucket{error="none",exception="none",method="GET",outcome="SUCCESS",status="200",uri="/actuator/prometheus",le="0.003844776"} 0
http_server_requests_seconds_bucket{error="none",exception="none",method="GET",outcome="SUCCESS",status="200",uri="/actuator/prometheus",le="0.004194304"} 0
http_server_requests_seconds_bucket{error="none",exception="none",method="GET",outcome="SUCCESS",status="200",uri="/actuator/prometheus",le="0.005592405"} 0
http_server_requests_seconds_bucket{error="none",exception="none",method="GET",outcome="SUCCESS",status="200",uri="/actuator/prometheus",le="0.006990506"} 5
http_server_requests_seconds_bucket{error="none",exception="none",method="GET",outcome="SUCCESS",status="200",uri="/actuator/prometheus",le="0.008388607"} 14
http_server_requests_seconds_bucket{error="none",exception="none",method="GET",outcome="SUCCESS",status="200",uri="/actuator/prometheus",le="0.009786708"} 27
```

## 12. Orders Persisted in MySQL Database

```powershell
PS> kubectl exec -n food-ordering deploy/mysql -- mysql -ufood -p*** -e 'SELECT id, order_id, items_json, created_at FROM food.food_orders;'
id	order_id	items_json	created_at
1	FOOD-1797582735588	[{"id":1,"name":"Margherita Pizza","price":249}]	2026-12-18 08:32:15
2	FOOD-1797583147433	[{"id":2,"name":"Veg Burger","price":129}]	2026-12-18 08:39:07
3	FOOD-1797583767423	[{"id":1,"name":"Margherita Pizza","price":249}]	2026-12-18 08:49:27
4	FOOD-1797584134863	[{"id":1,"name":"Margherita Pizza","price":249}]	2026-12-18 08:55:34
```

