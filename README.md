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


