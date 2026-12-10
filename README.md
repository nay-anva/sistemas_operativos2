# sistemas_operativos2

# SO2 Capstone – Semana 15
## Arquitectura orientada a eventos con Kubernetes, RabbitMQ, MinIO y Jaeger

**Asignatura:** Sistemas Operativos II  
**Práctica:** Semana 15 – Integración Capstone (EF18)  
**Entorno:** Ubuntu 24.04 sobre VMware  
**Orquestador:** Kubernetes mediante Kind  
**Clúster:** `so2-capstone`
**EQUIPO 3**

---

# 1. Descripción del proyecto

El proyecto implementa una arquitectura distribuida orientada a eventos (Event-Driven Architecture, EDA), utilizando Kubernetes para administrar los servicios y RabbitMQ como intermediario de mensajes.

La solución permite recibir documentos mediante una API REST, almacenarlos en MinIO, publicar eventos en RabbitMQ y procesarlos mediante trabajadores independientes (Workers).

También integra JWT para autenticación y Jaeger para observabilidad y trazabilidad distribuida.

## 1.1 Arquitectura

Componentes principales:

| Componente | Función |
|---|---|
| API Producer | Recibe documentos y genera eventos |
| Worker Consumer | Consume y procesa mensajes |
| RabbitMQ | Gestiona la cola de mensajes |
| MinIO | Almacena documentos y resultados |
| Jaeger | Recopila trazas distribuidas |
| Kubernetes | Orquesta y recupera los servicios |
| Ingress NGINX | Administra el acceso HTTP externo |

## 1.2 Flujo de procesamiento

1. El cliente solicita un token JWT.
2. El cliente envía un documento a la API.
3. La API valida el token.
4. El documento se almacena en MinIO.
5. La API publica un mensaje en RabbitMQ.
6. RabbitMQ entrega el mensaje al Worker.
7. El Worker procesa el documento.
8. El Worker confirma el mensaje mediante ACK manual.
9. Jaeger permite consultar las trazas instrumentadas.

---

# 2. Requisitos del entorno

- Ubuntu 24.04.
- Docker.
- Kind.
- kubectl.
- Python 3.
- Git.
- Conexión a Internet.
- VMware para ejecutar la máquina virtual.

Directorio principal:

```bash
cd ~/so2-capstone-semana15
```

Verificar herramientas:

```bash
docker --version
kubectl version --client
kind version
python3 --version
git --version
```

Verificar el espacio disponible:

```bash
df -h /
free -h
```

---

# 3. Configuración del clúster Kubernetes

El proyecto utiliza Kind con tres nodos:

- so2-capstone-control-plane
- so2-capstone-worker
- so2-capstone-worker2

## 3.1 Verificar clústeres existentes

```bash
kind get clusters
docker ps
```

Consultar los puertos ocupados:

```bash
sudo ss -ltnp | grep ':8080'
```

## 3.2 Error: puerto 8080 ocupado

Durante la creación inicial del clúster apareció el error:

```text
0.0.0.0:8080 is already allocated
```

La causa fue que un clúster anterior llamado `so2-cluster` mantenía ocupados los puertos 8080 y 8443.

Se identificaron los contenedores con:

```bash
docker ps
```

Se decidió eliminar el clúster anterior para liberar los puertos:

```bash
kind delete cluster --name so2-cluster
```

**Advertencia:** este comando elimina el clúster indicado. No debe ejecutarse sobre el clúster actual si contiene información que se desea conservar.

## 3.3 Crear el clúster

Con la configuración `kind-config.yaml`:

```bash
kind create cluster --config kind-config.yaml
```

La configuración contempla el mapeo:

| Puerto del host | Puerto del nodo |
|---|---|
| 8080 | 80 |
| 8443 | 443 |

## 3.4 Comprobar los nodos

```bash
kubectl get nodes -o wide
```

Comprobar los contenedores:

```bash
docker ps
```

Consultar el puerto de la API del clúster:

```bash
docker port so2-capstone-control-plane
```

---

# 4. Solución de problemas de conectividad Kubernetes

## 4.1 Error: TLS handshake timeout

Durante la configuración se presentó:

```text
Unable to connect to the server:
TLS handshake timeout
```

También se presentó:

```text
failed to download openapi
```

El problema estaba relacionado con la conectividad entre kubectl y el servidor API de Kubernetes.

Se revisaron los registros del nodo principal:

```bash
docker logs so2-capstone-control-plane --tail 80
```

Se revisaron los contenedores del runtime:

```bash
docker exec so2-capstone-control-plane crictl ps -a
```

Se revisaron recursos del sistema:

```bash
free -h
df -h /
```

**Criterio de solución:** comprobar que el nodo principal esté funcionando y que `kubectl get nodes` pueda consultar el API Server antes de aplicar manifiestos.

No se recomienda eliminar el clúster como primera medida ante este error.

## 4.2 Problema de rutas de red hacia Kind

La red Docker utilizada por Kind fue:

```text
172.18.0.0/16
```

Se identificaron los nodos y sus direcciones:

| Nodo | IP interna |
|---|---|
| Control Plane | 172.18.0.2 |
| Worker | 172.18.0.3 |
| Worker2 | 172.18.0.4 |

La interfaz Docker de la VM necesitó una ruta de acceso hacia esa red.

Se aplicó temporalmente:

```bash
sudo ip addr add 172.18.0.1/16 dev br-c5473a2c39dc
```

**Importante:** la interfaz y la dirección corresponden al entorno donde se ejecutó esta solución. Pueden cambiar después de reiniciar Docker o la máquina virtual.

---

# 5. Estructura del proyecto

La estructura utilizada es:

```text
so2-capstone-semana15/
│
├── client/
│   └── load_and_resilience_test.py
│
├── services/
│   ├── api-producer/
│   │   ├── main.py
│   │   ├── requirements.txt
│   │   └── Dockerfile
│   │
│   └── worker-consumer/
│       ├── main.py
│       ├── requirements.txt
│       └── Dockerfile
│
├── k8s/
│   ├── 00-namespace.yaml
│   ├── 01-secrets.yaml
│   ├── 02-minio.yaml
│   ├── 03-rabbitmq.yaml
│   ├── 04-jaeger.yaml
│   ├── 05-api-producer.yaml
│   ├── 06-worker-consumer.yaml
│   └── 07-ingress.yaml
│
├── kind-config.yaml
├── experimentos/
└── README.md
```

La carpeta `experimentos/` es opcional para este proyecto; los archivos de la práctica Capstone se encuentran organizados en `k8s/`, `services/` y `client/`.

---

# 6. Construcción de imágenes Docker

Se construyen las imágenes de la API y del Worker.

Desde el directorio principal:

```bash
docker build --network=host \
  -t so2-capstone-api:1.0 \
  services/api-producer/
```

```bash
docker build --network=host \
  -t so2-capstone-worker:1.0 \
  services/worker-consumer/
```

## 6.1 Error de conexión durante la construcción

Durante las construcciones se presentaron problemas de DNS y conectividad de Docker al descargar dependencias.

Se utilizó:

```bash
docker build --network=host ...
```

Esto permitió utilizar la conectividad de red del host durante la construcción.

Para instalaciones de dependencias Python con tiempos de espera:

```bash
pip install --default-timeout=300 --retries=10 -r requirements.txt
```

## 6.2 Verificar imágenes

```bash
docker images
```

Comprobar que existan:

```text
so2-capstone-api
so2-capstone-worker
```

## 6.3 Cargar imágenes en Kind

Si las imágenes se construyeron en el Docker del host y no están disponibles en los nodos:

```bash
kind load docker-image so2-capstone-api:1.0 --name so2-capstone
```

```bash
kind load docker-image so2-capstone-worker:1.0 --name so2-capstone
```

---

# 7. Despliegue de Kubernetes

El despliegue se realiza desde el directorio principal.

## 7.1 Aplicar todos los manifiestos

```bash
kubectl apply -f k8s/
```

Este comando aplica los recursos contenidos en los archivos YAML de la carpeta.

## 7.2 Verificar el namespace

```bash
kubectl get namespaces
```

Debe aparecer:

```text
so2-capstone
```

## 7.3 Revisar Pods

```bash
kubectl get pods -n so2-capstone
```

Consultar nodos y direcciones:

```bash
kubectl get pods -n so2-capstone -o wide
```

Consultar servicios:

```bash
kubectl get services -n so2-capstone
```

Consultar Ingress:

```bash
kubectl get ingress -n so2-capstone
```

Consultar PVC:

```bash
kubectl get pvc -n so2-capstone
```

**Resultado esperado:** los Pods deben encontrarse en estado `Running` y sus contenedores deben estar listos (`READY`).

---

# 8. Solución del problema RabbitMQ CrashLoopBackOff

Durante el despliegue RabbitMQ presentó:

```text
CrashLoopBackOff
```

Se revisaron sus registros:

```bash
kubectl logs -n so2-capstone deployment/rabbitmq
```

Se inspeccionó el Pod:

```bash
kubectl describe pod -n so2-capstone -l app=rabbitmq
```

El problema estaba relacionado con los tiempos de inicialización y las sondas de salud.

## 8.1 Ajustes realizados

Se aumentaron los recursos:

```yaml
resources:
  requests:
    cpu: 250m
    memory: 512Mi
  limits:
    cpu: 1000m
    memory: 1Gi
```

Se incorporó una `startupProbe`:

```yaml
startupProbe:
  exec:
    command:
      - rabbitmq-diagnostics
      - -q
      - ping
  periodSeconds: 10
  timeoutSeconds: 10
  failureThreshold: 30
```

Se configuró `readinessProbe`:

```yaml
readinessProbe:
  exec:
    command:
      - rabbitmq-diagnostics
      - -q
      - ping
  initialDelaySeconds: 15
  periodSeconds: 10
  timeoutSeconds: 10
  failureThreshold: 3
```

Se configuró `livenessProbe`:

```yaml
livenessProbe:
  exec:
    command:
      - rabbitmq-diagnostics
      - -q
      - status
  initialDelaySeconds: 30
  periodSeconds: 20
  timeoutSeconds: 10
  failureThreshold: 3
```

Se aplicaron los cambios:

```bash
kubectl apply -f k8s/03-rabbitmq.yaml
```

Se verificó el resultado:

```bash
kubectl get pods -n so2-capstone
```

Se revisaron nuevamente los registros:

```bash
kubectl logs -n so2-capstone deployment/rabbitmq
```

Se confirmó el inicio del servidor y del listener AMQP en el puerto 5672.

**Resultado observado:** RabbitMQ alcanzó `1/1 Running`.

**Advertencia:** no eliminar `rabbitmq-pvc`, ya que contiene datos persistentes.

---

# 9. Configuración de Ingress NGINX

Se instaló el controlador para Kind mediante el manifiesto oficial:

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
```

Se verificaron los Pods:

```bash
kubectl get pods -n ingress-nginx -o wide
```

Se consultaron los servicios:

```bash
kubectl get services -n ingress-nginx
```

Se consultó el Ingress:

```bash
kubectl get ingress -n so2-capstone
```

## 9.1 Problema de ubicación del controlador

El controlador quedó programado en:

```text
so2-capstone-worker2
```

Sin embargo, los puertos 8080 y 8443 estaban publicados en el nodo:

```text
so2-capstone-control-plane
```

Por esta razón, acceder a:

```text
http://localhost:8080/health
```

produjo:

```text
Recv failure: Connection reset by peer
```

El controlador estaba ejecutándose, pero no estaba ubicado en el nodo que recibía el tráfico publicado por Kind.

**Estado:** se identificó la causa y se utilizó un método alternativo de acceso a la API mediante `kubectl port-forward`.

La corrección definitiva del enrutamiento Ingress debe verificarse antes de afirmar que el acceso L7 externo funciona.

---

# 10. Acceso alternativo a la API mediante port-forward

Para continuar las pruebas sin depender del Ingress se utilizó el servicio interno de la API.

En una primera terminal:

```bash
kubectl port-forward -n so2-capstone \
  svc/api-producer-service 8081:80
```

Salida esperada:

```text
Forwarding from 127.0.0.1:8081 -> 8000
Forwarding from [::1]:8081 -> 8000
```

En una segunda terminal:

```bash
curl -i http://localhost:8081/health
```

**Resultado comprobado:**

```text
HTTP/1.1 200 OK
```

Respuesta JSON:

```json
{
  "status": "ok",
  "pod": "api-producer-55898c4d84-zv69t"
}
```

Este resultado confirma que la API está disponible mediante el Service de Kubernetes.

La terminal que mantiene el `port-forward` debe permanecer abierta.

## 10.1 Acceso desde Windows a través de VMware

Por defecto, `kubectl port-forward` escucha en localhost de Ubuntu.

Para permitir el acceso desde otra máquina de la red local se puede utilizar:

```bash
kubectl port-forward --address 0.0.0.0 \
  svc/jaeger-service 16686:16686 -n so2-capstone
```

La dirección de la VM utilizada durante la práctica fue:

```text
192.168.187.132
```

En el navegador de Windows se puede acceder mediante la IP de la VM, siempre que la red de VMware y el firewall permitan la conexión.

Se recomienda utilizar esta opción solamente en redes de confianza.

---

# 11. Acceso a las consolas administrativas

Cada comando debe ejecutarse en una terminal independiente.

## 11.1 RabbitMQ

```bash
kubectl port-forward --address 0.0.0.0 \
  svc/rabbitmq-service 15672:15672 -n so2-capstone
```

URL:

```text
http://192.168.187.132:15672
```

Credenciales configuradas:

- Usuario: `so2broker`
- Contraseña: consultar el Secret de Kubernetes.

## 11.2 MinIO

```bash
kubectl port-forward --address 0.0.0.0 \
  svc/minio-service 9001:9001 -n so2-capstone
```

URL:

```text
http://192.168.187.132:9001
```

Credenciales configuradas:

- Usuario: `capadmin`
- Contraseña: consultar el Secret de Kubernetes.

## 11.3 Jaeger

```bash
kubectl port-forward --address 0.0.0.0 \
  svc/jaeger-service 16686:16686 -n so2-capstone
```

URL:

```text
http://192.168.187.132:16686
```

---

# 12. Configuración de seguridad y Secrets

Los datos sensibles se almacenan en Kubernetes Secrets.

Archivo:

```text
k8s/01-secrets.yaml
```

Nombre del Secret:

```text
capstone-secrets
```

Variables utilizadas:

- MINIO_ROOT_USER
- MINIO_ROOT_PASSWORD
- RABBITMQ_DEFAULT_USER
- RABBITMQ_DEFAULT_PASS
- JWT_SECRET_KEY

Consultar los Secrets:

```bash
kubectl get secrets -n so2-capstone
```

Inspeccionar el Secret sin imprimir sus valores:

```bash
kubectl describe secret capstone-secrets -n so2-capstone
```

Verificar variables configuradas en un Deployment:

```bash
kubectl describe deployment api-producer -n so2-capstone
```

**Recomendación de seguridad:** no publicar contraseñas, tokens JWT ni valores codificados de Secrets en el repositorio Git. Para producción, utilizar un sistema de gestión de secretos y rotación de credenciales.

---

# 13. Pruebas funcionales de la API

La API cuenta con los siguientes endpoints:

| Método | Endpoint | Función |
|---|---|---|
| GET | /health | Verifica disponibilidad |
| POST | /auth/token | Genera token JWT |
| POST | /orders/upload | Recibe documentos |
| GET | /orders/status | Consulta estado |

URL base para las pruebas actuales:

```text
http://localhost:8081
```

## 13.1 Verificar salud

```bash
curl -i http://localhost:8081/health
```

Resultado esperado:

```text
HTTP/1.1 200 OK
```

## 13.2 Obtener token JWT

El endpoint recibe las credenciales mediante parámetros de consulta.

Ejemplo de solicitud:

```bash
curl -i -X POST \
  "http://localhost:8081/auth/token?username=equipo-capstone"
```

La respuesta debe revisarse para confirmar la generación del token.

**Nota:** el método exacto de autenticación y los parámetros requeridos deben coincidir con la implementación actual de `services/api-producer/main.py`.

## 13.3 Subir documentos

El cliente de pruebas utiliza:

```text
POST /orders/upload
```

La respuesta satisfactoria prevista por la rúbrica es:

```text
202 Accepted
```

Debe comprobarse que el documento se almacene y que el evento se publique en RabbitMQ.

## 13.4 Consultar estado

```text
GET /orders/status
```

El endpoint permite consultar el estado de los documentos según la lógica implementada.

---

# 14. Prueba de carga

El script utilizado es:

```text
client/load_and_resilience_test.py
```

La configuración solicitada por la práctica es:

- 30 documentos.
- 5 trabajadores concurrentes.

## 14.1 Configurar URL base

El script utiliza:

```python
BASE_URL = "http://localhost:8081"
```

Para modificar la URL desde Bash:

```bash
sed -i 's|http://localhost:8080|http://localhost:8081|' \
  client/load_and_resilience_test.py
```

Verificar:

```bash
grep -n BASE_URL client/load_and_resilience_test.py
```

## 14.2 Activar entorno virtual

En el proyecto se utilizó el entorno virtual ubicado en `client/.venv`:

```bash
source client/.venv/bin/activate
```

Si no existe, comprobar la ubicación:

```bash
find . -maxdepth 4 -name activate -type f
```

## 14.3 Ejecutar la prueba

Mantener activo el `port-forward` de la API en otra terminal.

Ejecutar:

```bash
python3 client/load_and_resilience_test.py \
  --total 30 --workers 5
```

## 14.4 Evidencias necesarias

Guardar los resultados reales de:

- Total de documentos enviados.
- Documentos procesados.
- Documentos fallidos.
- Tiempo de respuesta.
- Errores HTTP.
- Tiempo total de ejecución.

No se debe afirmar que se procesaron los 30 documentos hasta verificar los resultados del script, los logs y el almacenamiento.

---

# 15. Revisión de logs y eventos

## 15.1 Logs de productores

```bash
kubectl logs -n so2-capstone \
  -l app=api-producer --tail=25
```

## 15.2 Logs de consumidores

```bash
kubectl logs -n so2-capstone \
  -l app=worker-consumer --tail=25
```

## 15.3 Eventos de Kubernetes

```bash
kubectl get events -n so2-capstone \
  --sort-by='.lastTimestamp'
```

## 15.4 Revisar el Service

```bash
kubectl describe service api-producer-service \
  -n so2-capstone
```

## 15.5 Revisar Ingress

```bash
kubectl describe ingress capstone-ingress \
  -n so2-capstone
```

Los logs deben revisarse para identificar mensajes recibidos, procesados, errores e identificadores de correlación (`correlation_id`), siempre que estén implementados en el código.

---

# 16. Prueba de resiliencia

La prueba consiste en provocar la caída de un Pod Worker durante el procesamiento de documentos.

## 16.1 Observar los Pods

```bash
kubectl get pods -n so2-capstone -o wide
```

## 16.2 Observar continuamente

```bash
kubectl get pods -n so2-capstone -w
```

## 16.3 Eliminar un Worker

Durante la prueba:

```bash
kubectl delete pod -n so2-capstone \
  -l app=worker-consumer
```

Este comando elimina los Pods que coincidan con la etiqueta indicada. El Deployment debe crear nuevamente las réplicas deseadas.

## 16.4 Verificar recuperación

```bash
kubectl get pods -n so2-capstone
```

Consultar eventos:

```bash
kubectl get events -n so2-capstone \
  --sort-by='.lastTimestamp'
```

Consultar logs:

```bash
kubectl logs -n so2-capstone \
  -l app=worker-consumer --tail=50
```

## 16.5 Criterios de aprobación

- Kubernetes crea nuevamente el Pod.
- RabbitMQ conserva los mensajes no confirmados.
- El Worker vuelve a consumir los mensajes pendientes.
- No se pierden documentos.
- Los documentos no se procesan incorrectamente más de una vez.

La ausencia de pérdida de datos debe comprobarse mediante los objetos almacenados y los registros de procesamiento. La recuperación del Pod por sí sola no demuestra cero pérdida.

---

# 17. Verificación de persistencia MinIO

Consultar los PVC:

```bash
kubectl get pvc -n so2-capstone
```

Consultar el Pod:

```bash
kubectl get pods -n so2-capstone -l app=minio
```

Consultar los detalles del volumen:

```bash
kubectl describe pvc -n so2-capstone
```

Para la prueba de persistencia:

1. Subir documentos.
2. Comprobar su presencia en MinIO.
3. Reiniciar el Pod de MinIO sin eliminar el PVC.
4. Comprobar nuevamente los objetos.

**No eliminar los PVC durante esta prueba.**

---

# 18. Verificación de RabbitMQ

Consultar el Pod:

```bash
kubectl get pods -n so2-capstone -l app=rabbitmq
```

Consultar registros:

```bash
kubectl logs -n so2-capstone deployment/rabbitmq
```

Consultar el Service:

```bash
kubectl describe service rabbitmq-service \
  -n so2-capstone
```

En la interfaz web se debe comprobar:

- Existencia de `doc.processing`.
- Configuración durable.
- Publicación de mensajes.
- Mensajes pendientes.
- Mensajes sin ACK.
- Confirmación de los mensajes procesados.

La configuración de ACK manual debe verificarse en el código del consumidor y mediante una prueba de fallo durante el procesamiento.

---

# 19. Verificación de Jaeger

Consultar el Pod:

```bash
kubectl get pods -n so2-capstone -l app=jaeger
```

Consultar registros:

```bash
kubectl logs -n so2-capstone deployment/jaeger
```

Consultar el Service:

```bash
kubectl describe service jaeger-service \
  -n so2-capstone
```

Abrir la interfaz:

```text
http://192.168.187.132:16686
```

Buscar las trazas generadas por la API y comprobar su duración, operaciones y marcas de tiempo.

Para demostrar trazabilidad entre productor y consumidor, ambos componentes deben estar instrumentados y propagar el contexto de trazas.

---

# 20. Comandos de diagnóstico general

## Pods

```bash
kubectl get pods -n so2-capstone
```

## Deployments

```bash
kubectl get deployments -n so2-capstone
```

## Servicios

```bash
kubectl get svc -n so2-capstone
```

## Todos los recursos

```bash
kubectl get all -n so2-capstone
```

## Describir un Pod

```bash
kubectl describe pod NOMBRE_DEL_POD \
  -n so2-capstone
```

## Consultar logs anteriores de un contenedor reiniciado

```bash
kubectl logs NOMBRE_DEL_POD \
  -n so2-capstone --previous
```

## Consultar consumo de recursos

```bash
kubectl top pods -n so2-capstone
```

Este último comando requiere que Metrics Server esté instalado y operativo.

---

# 21. Solución de problemas: resumen

| Problema | Causa identificada | Solución aplicada o alternativa |
|---|---|---|
| Puerto 8080 ocupado | Clúster anterior activo | Identificar contenedores y retirar el clúster anterior |
| TLS handshake timeout | Problema de comunicación con API Server | Revisar logs del control plane y recursos |
| Error OpenAPI | Kubernetes API no accesible | Recuperar conectividad antes de aplicar manifiestos |
| Docker build con fallos de red | DNS y conectividad de Docker | Construcción con `--network=host` |
| RabbitMQ CrashLoopBackOff | Inicialización y sondas | Ajustar recursos y probes |
| Ingress devuelve Connection reset | Controller en worker2 y puertos publicados en control-plane | Usar port-forward al Service de la API |
| Puerto 8081 no conecta | Port-forward no activo | Mantener abierta la terminal que ejecuta el comando |
| No existe `.venv/bin/activate` | Ruta incorrecta del entorno virtual | Activar `client/.venv/bin/activate` |

---

# 22. Seguridad y recomendaciones

- No subir archivos `.env` con contraseñas al repositorio.
- No publicar valores de Kubernetes Secrets.
- No almacenar tokens JWT en capturas.
- No eliminar PVC durante las pruebas de persistencia.
- No exponer las consolas administrativas a redes públicas.
- Mantener imágenes versionadas.
- Documentar los cambios realizados en los manifiestos.
- Utilizar Git para controlar versiones.

---

# 23. Lista de verificación de la rúbrica

| Criterio | Evidencia requerida |
|---|---|
| Despliegue reproducible | `kubectl apply -f k8s/` y Pods operativos |
| API Producer | HTTP 202 Accepted |
| RabbitMQ | Cola durable y ACK manual |
| Worker | Procesamiento correcto |
| Resiliencia | Eliminación y recuperación automática de Pod |
| Cero pérdida | Conciliación de documentos y mensajes |
| Mejora técnica | Idempotencia SHA-256, métricas u otra mejora demostrada |
| Seguridad | JWT y Kubernetes Secrets |
| Almacenamiento | MinIO y PVC persistentes |
| Redes | ClusterIP e Ingress |
| Observabilidad | Trazas consultables en Jaeger |
| Repositorio | README, código y evidencias |
| Documentación | PDF, diagrama, métricas y referencias APA |

---

# 24. Estado de avance

Al momento de elaborar este documento se comprobó:

- Clúster Kind `so2-capstone` con tres nodos.
- RabbitMQ, MinIO, Jaeger, API y Workers en estado `Running`.
- RabbitMQ recuperado de su problema inicial de sondas.
- API accesible mediante `kubectl port-forward`.
- Endpoint `/health` respondiendo HTTP 200.
- Ingress instalado, aunque su acceso externo todavía requiere corrección.
- Prueba de carga de 30 documentos y prueba de resiliencia pendientes de validación final.

Los resultados de carga, recuperación, idempotencia, persistencia y trazabilidad deben completarse con evidencias reales antes de considerar la rúbrica satisfecha.

---

# 25. Conclusión

La práctica integra servicios distribuidos mediante Kubernetes y una arquitectura orientada a eventos. Se utilizan RabbitMQ para desacoplar productores y consumidores, MinIO para almacenamiento de objetos, JWT para proteger las solicitudes y Jaeger para observabilidad.

Durante la implementación se resolvieron problemas de puertos ocupados, conectividad del API Server, descarga de dependencias Docker, sondas de RabbitMQ y acceso externo a la API.

El siguiente objetivo es completar las pruebas de carga y resiliencia, validar la integridad de los documentos y recopilar las evidencias necesarias para la evaluación final.
---

# 26. Apagado seguro del entorno

Una vez finalizadas las pruebas, no es necesario eliminar el clúster Kubernetes para apagar la máquina virtual o la computadora.

El clúster Kind puede conservarse para continuar trabajando posteriormente.

## 26.1 Verificar el estado antes de apagar

Comprobar los nodos:

```bash
kubectl get nodes
```

Comprobar los Pods:

```bash
kubectl get pods -n so2-capstone -o wide
```

Comprobar los PVC:

```bash
kubectl get pvc -n so2-capstone
```

Comprobar RabbitMQ:

```bash
kubectl get endpoints rabbitmq-service -n so2-capstone
```

Se recomienda verificar que los servicios estén funcionando y que no existan procesos de pruebas de carga en ejecución.

## 26.2 Respaldar las configuraciones de Kubernetes

Crear una carpeta para los respaldos:

```bash
mkdir -p ~/respaldo-capstone
```

Guardar los recursos del namespace:

```bash
kubectl get all -n so2-capstone -o yaml \
  > ~/respaldo-capstone/recursos.yaml
```

Guardar la configuración de los PVC:

```bash
kubectl get pvc -n so2-capstone -o yaml \
  > ~/respaldo-capstone/pvc.yaml
```

Guardar los nodos:

```bash
kubectl get nodes -o yaml \
  > ~/respaldo-capstone/nodos.yaml
```

**Importante:** estos archivos respaldan definiciones y configuraciones de Kubernetes, pero no contienen una copia completa de los documentos almacenados en MinIO ni de los datos internos de RabbitMQ. Para proteger esos datos se requiere un respaldo específico de los volúmenes o de los objetos almacenados.

## 26.3 Apagar el entorno

Después de comprobar que las pruebas finalizaron:

1. Detener los comandos `kubectl port-forward` presionando `Ctrl + C` en las terminales correspondientes.
2. Cerrar las terminales de pruebas.
3. Apagar Ubuntu desde el sistema operativo.
4. Apagar la máquina virtual desde VMware.
5. Finalmente, apagar la computadora si es necesario.

No ejecutar `kind delete cluster` para realizar un apagado normal.

---

# 27. Recuperación del proyecto después de apagar la computadora

Cuando se vuelva a encender el equipo, se recomienda seguir este procedimiento.

## 27.1 Encender la máquina virtual

Iniciar VMware y encender la máquina virtual Ubuntu 24.04.

Comprobar que Docker esté disponible:

```bash
docker --version
```

Comprobar el estado de Docker:

```bash
sudo systemctl status docker
```

Si Docker está detenido, iniciarlo:

```bash
sudo systemctl start docker
```

## 27.2 Comprobar los contenedores de Kind

Consultar los contenedores:

```bash
docker ps -a
```

Identificar los tres nodos:

- `so2-capstone-control-plane`
- `so2-capstone-worker`
- `so2-capstone-worker2`

Si los contenedores existen, pero aparecen detenidos, iniciarlos:

```bash
docker start so2-capstone-control-plane so2-capstone-worker so2-capstone-worker2
```

Este comando solamente debe ejecutarse cuando los tres contenedores estén detenidos. Si ya están activos, no es necesario.

**No ejecutar `kind create cluster` si el clúster ya existe.**

## 27.3 Verificar el clúster Kubernetes

Consultar los clústeres Kind:

```bash
kind get clusters
```

Consultar los nodos:

```bash
kubectl get nodes -o wide
```

Esperar a que los nodos estén disponibles:

```bash
kubectl wait --for=condition=Ready nodes --all --timeout=180s
```

Resultado esperado:

- `so2-capstone-control-plane`: Ready
- `so2-capstone-worker`: Ready
- `so2-capstone-worker2`: Ready

Si Kubernetes no responde, revisar los registros del control plane:

```bash
docker logs so2-capstone-control-plane --tail 80
```

## 27.4 Verificar los servicios del proyecto

Consultar los Pods:

```bash
kubectl get pods -n so2-capstone -o wide
```

Consultar los Deployments:

```bash
kubectl get deployments -n so2-capstone
```

Consultar los servicios:

```bash
kubectl get svc -n so2-capstone
```

Esperar a que los Pods estén disponibles:

```bash
kubectl wait --for=condition=Ready pod --all \
  -n so2-capstone --timeout=300s
```

Este comando puede finalizar con error si algún Pod tiene problemas de arranque. En ese caso, revisar el Pod afectado antes de modificar recursos.

## 27.5 Verificar RabbitMQ

Comprobar el Deployment:

```bash
kubectl rollout status deployment/rabbitmq \
  -n so2-capstone --timeout=300s
```

Comprobar el Pod:

```bash
kubectl get pods -n so2-capstone -l app=rabbitmq
```

Comprobar los endpoints:

```bash
kubectl get endpoints rabbitmq-service -n so2-capstone
```

El servicio debe mostrar una dirección IP y los puertos AMQP `5672` y de administración `15672`.

## 27.6 Recuperar el acceso a la API

Abrir una primera terminal y ejecutar:

```bash
kubectl port-forward -n so2-capstone \
  svc/api-producer-service 8081:80
```

Mantener esa terminal abierta.

En una segunda terminal comprobar:

```bash
curl -i http://localhost:8081/health
```

Resultado esperado:

```text
HTTP/1.1 200 OK
```

Consultar también el estado:

```bash
curl -i http://localhost:8081/orders/status
```

Si ambos endpoints responden correctamente, se puede continuar con las pruebas funcionales.

---

# 28. Procedimiento de recuperación ante errores

Si después de encender la computadora algún servicio no funciona, no eliminar inmediatamente el clúster.

Primero identificar el problema.

## 28.1 Revisar todos los Pods

```bash
kubectl get pods -n so2-capstone -o wide
```

Identificar estados como:

- `Pending`
- `ContainerCreating`
- `CrashLoopBackOff`
- `ImagePullBackOff`
- `Error`

## 28.2 Revisar eventos

```bash
kubectl get events -n so2-capstone \
  --sort-by='.lastTimestamp'
```

## 28.3 Revisar logs de RabbitMQ

```bash
kubectl logs -n so2-capstone deployment/rabbitmq --tail=80
```

## 28.4 Revisar información del Pod RabbitMQ

```bash
kubectl describe pod -n so2-capstone -l app=rabbitmq
```

Comprobar especialmente:

- Estado del contenedor.
- Número de reinicios.
- Eventos de Kubernetes.
- Sondas de salud.
- Recursos asignados.
- Montaje del PVC.

## 28.5 Revisar logs de los Workers

```bash
kubectl logs -n so2-capstone \
  -l app=worker-consumer --tail=40 --prefix
```

Buscar errores de conexión con RabbitMQ y confirmar si los consumidores pueden recibir mensajes.

## 28.6 Revisar los logs de la API

```bash
kubectl logs -n so2-capstone \
  -l app=api-producer --tail=40 --prefix
```

Comprobar si existen errores de conexión con RabbitMQ o MinIO.

**Importante:** no eliminar los PVC ni reconstruir el clúster como primera solución. Primero identificar la causa del error.

---

# 29. Verificación de la configuración de RabbitMQ

Durante la práctica se presentaron problemas con las sondas de salud de RabbitMQ, por lo que se ajustó la configuración para comprobar la disponibilidad del puerto AMQP.

Consultar la configuración activa:

```bash
kubectl describe pod -n so2-capstone -l app=rabbitmq
```

La configuración aplicada al Deployment utiliza sondas TCP sobre el puerto `5672`:

```yaml
startupProbe:
  tcpSocket:
    port: 5672
  periodSeconds: 10
  timeoutSeconds: 5
  failureThreshold: 60

readinessProbe:
  tcpSocket:
    port: 5672
  periodSeconds: 10
  timeoutSeconds: 5
  failureThreshold: 3

livenessProbe:
  tcpSocket:
    port: 5672
  initialDelaySeconds: 60
  periodSeconds: 20
  timeoutSeconds: 5
  failureThreshold: 3
```

**Importante:** comprobar que `k8s/03-rabbitmq.yaml` tenga la misma configuración activa. Si el manifiesto conserva las sondas anteriores, actualizarlo antes de volver a aplicar los manifiestos, para evitar que una aplicación posterior restaure la configuración antigua.

No modificar ni eliminar el PVC `rabbitmq-pvc` durante esta recuperación.

---

# 30. Limpieza completa del clúster

La eliminación del clúster es una operación de limpieza definitiva y no forma parte del apagado normal del equipo.

## 30.1 ¿Cuándo utilizarla?

Ejecutar la eliminación únicamente cuando:

- La práctica haya terminado definitivamente.
- Ya no se necesite presentar el entorno desplegado.
- Se hayan guardado los archivos y evidencias.
- Se hayan respaldado los datos persistentes que se deseen conservar.
- Se tenga la autorización para eliminar el entorno.

## 30.2 Comprobar el clúster antes de eliminarlo

```bash
kind get clusters
```

Debe aparecer:

```text
so2-capstone
```

## 30.3 Eliminar el clúster

```bash
kind delete cluster --name so2-capstone
```

Este comando elimina los nodos del clúster Kind y los recursos Kubernetes asociados.

**Advertencia:** los datos de los volúmenes asociados pueden perderse. No debe utilizarse para reiniciar servicios ni para solucionar problemas menores.

## 30.4 Comprobar la eliminación

```bash
kind get clusters
```

Consultar los contenedores:

```bash
docker ps -a
```

---

# 31. Checklist de inicio para el día de la presentación

Antes de comenzar la demostración, comprobar los siguientes puntos:

| Verificación | Comando | Resultado esperado |
|---|---|---|
| Docker activo | `docker ps` | Contenedores disponibles |
| Clúster existente | `kind get clusters` | so2-capstone |
| Nodos | `kubectl get nodes` | 3 nodos Ready |
| Pods | `kubectl get pods -n so2-capstone` | Todos disponibles |
| API | `curl -i http://localhost:8081/health` | HTTP 200 |
| RabbitMQ | `kubectl get endpoints rabbitmq-service -n so2-capstone` | Endpoint disponible |
| MinIO | `kubectl get pods -n so2-capstone -l app=minio` | Pod Running |
| Jaeger | `kubectl get pods -n so2-capstone -l app=jaeger` | Pod Running |
| Workers | `kubectl get pods -n so2-capstone -l app=worker-consumer` | Réplicas disponibles |
| Estado de órdenes | `curl -i http://localhost:8081/orders/status` | Respuesta HTTP satisfactoria |

La prueba de carga debe ejecutarse únicamente después de verificar que la API, RabbitMQ y los consumidores estén disponibles.

---

# 32. Recomendación final de mantenimiento

Para conservar el entorno de trabajo:

1. Mantener el clúster Kind mientras la práctica siga en desarrollo.
2. No ejecutar `kind delete cluster` cada vez que se apague la computadora.
3. Conservar los manifiestos YAML y las imágenes Docker.
4. Respaldar los datos persistentes de MinIO y RabbitMQ.
5. Verificar los nodos y Pods después de iniciar la máquina virtual.
6. Comprobar RabbitMQ antes de ejecutar pruebas de carga.
7. Mantener disponible el `port-forward` durante las pruebas.
8. Guardar las evidencias de funcionamiento para la exposición.

**Conclusión:** el apagado normal de la computadora no requiere eliminar el clúster. Al volver a iniciar Ubuntu, Docker y los nodos Kind, se debe comprobar el estado de Kubernetes y recuperar los servicios que lo necesiten. De esta manera se evita reconstruir el entorno innecesariamente y se protege la información persistente del proyecto.
