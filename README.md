# upc-hello

Aplicación Node.js mínima en el puerto 8080, empacada con Docker.

## Estructura
```
upc-hello/
├─ server.js
├─ package.json
└─ Dockerfile
```

## Construcción
```bash
docker build -t upc/hello:v1 .
```

## Ejecución y validación
```bash
docker run -d --name upc-hello -p 8080:8080 upc/hello:v1
curl -s localhost:8080        # hello world
curl -s localhost:8080/health # ok
```

## Crear `/.health` dentro del contenedor
```bash
# Interactivo
docker exec -it upc-hello sh
echo ok > /.health
cat /.health
exit



## Diferencia breve: `run` vs `exec`
- `docker run`: crea y arranca un **contenedor nuevo** desde una imagen. Permite configurar puertos, volúmenes y variables en la creación.
- `docker exec`: ejecuta un comando en un **contenedor ya en ejecución**. No crea un contenedor nuevo.

## Kubernetes


# Namespace por defecto
```bash
kubectl apply -f k8s/namespace.yaml
kubectl config set-context --current --namespace=upc-devops
```

## Deployment y Service
Aplicar los recursos:
```bash
kubectl apply -f k8s/web-hello-deployment.yaml
kubectl apply -f k8s/web-hello-service.yaml
```

Características clave:
- Imagen `nginx:1.25` (puede sustituirse por `upc/hello:v1`).
- Variable `APP_NAME=upc-devops` en los contenedores.
- Requests/Limits: `100m/128Mi` y `250m/256Mi`.
- `readinessProbe` HTTP a `/` en el puerto 80.
- Service `ClusterIP` `web-hello-svc` escuchando en el puerto 80.

## Observabilidad
Comandos sugeridos:
```bash
kubectl get pods -l app=web-hello
kubectl get events -n upc-devops
# Obtener el nombre de un pod y revisar sus logs
POD="$(kubectl get pods -l app=web-hello -o jsonpath='{.items[0].metadata.name}')"
kubectl logs "$POD"
kubectl describe deployment/web-hello
kubectl describe service/web-hello-svc
```

Hallazgos:
1. Los eventos del namespace muestran cómo Kubernetes espera a que la `readinessProbe` devuelva 200 OK antes de marcar los pods como disponibles, evitando tráfico prematuro.
2. Al inspeccionar los `describe`, se observa que las tres réplicas del Deployment comparten la misma configuración de recursos y variable `APP_NAME`, lo que facilita diagnósticos consistentes entre pods.

## Operaciones
```bash

# Escalar a 5 réplicas y verificar
kubectl scale deployment/web-hello --replicas=5
kubectl get deploy/web-hello -w

# Reinicio controlado y revisar historial
kubectl rollout restart deployment/web-hello
kubectl rollout status deployment/web-hello
kubectl rollout history deployment/web-hello

# Probar la aplicación desde el host (sin Ingress)
kubectl port-forward service/web-hello-svc 8080:80
curl -s localhost:8080
```
