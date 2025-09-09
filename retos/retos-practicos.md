# Reto Práctico 1

## Integración continua con **GitHub Actions** para construir una imagen Docker y publicarla en **Docker Hub**

### 1) Objetivo

* Construir el artefacto (JAR) del microservicio Java.
* Construir la imagen Docker a partir del JAR.
* Publicar la imagen en Docker Hub con etiquetas trazables.

### 2) Prerrequisitos

* Contar con un repositorio en GitHub que incluya el microservicio (Maven o Gradle).
* Contar con un `Dockerfile` válido en la raíz del proyecto.
* Contar con cuenta y repositorio en Docker Hub (por ejemplo `docker.io/<usuario>/demo-micro`).
* Configurar en **GitHub → Settings → Secrets and variables → Actions**:

  * `DOCKERHUB_USERNAME` (usuario de Docker Hub).
  * `DOCKERHUB_TOKEN` (token de acceso de Docker Hub).

### 3) Estructura mínima del proyecto

```
.
├─ src/...
├─ pom.xml               # o build.gradle
├─ Dockerfile
└─ .github/workflows/ci-dockerhub.yml
```

### 4) Definir `Dockerfile` (ejemplo con Maven)

```dockerfile
# Dockerfile
FROM eclipse-temurin:17-jre-alpine
ARG JAR_FILE=target/*.jar
COPY ${JAR_FILE} /app.jar
EXPOSE 8080
ENTRYPOINT ["java","-jar","/app.jar"]
```

> En caso de usar Gradle, reemplazar `ARG JAR_FILE=target/*.jar` por `ARG JAR_FILE=build/libs/*.jar`.

### 5) Crear workflow de GitHub Actions

* Crear el archivo `.github/workflows/ci-dockerhub.yml` con el siguiente contenido:

```yaml
name: CI - Build & Push Docker (Docker Hub)

on:
  push:
    branches: [ "main" ]
    tags: [ "v*" ]
  pull_request:
    branches: [ "main" ]

env:
  REGISTRY: docker.io
  IMAGE_NAME: ${{ secrets.DOCKERHUB_USERNAME }}/demo-micro
  JAVA_VERSION: '17'

jobs:
  build-and-push:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: ${{ env.JAVA_VERSION }}
          cache: maven

      - name: Build jar (Maven)
        run: mvn -B -DskipTests clean package

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Docker metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=ref,event=branch
            type=ref,event=tag
            type=sha

      - name: Build and push image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```

### Resumen

1. **Subir** el código del microservicio al repositorio de GitHub.
2. **Crear** el `Dockerfile` en la raíz del proyecto.
3. **Configurar** los secrets `DOCKERHUB_USERNAME` y `DOCKERHUB_TOKEN` en el repositorio.
4. **Crear** el workflow en `.github/workflows/ci-dockerhub.yml`.
5. **Realizar** un commit a la rama `main` o **crear** un tag con formato `vX.Y.Z`.
6. **Verificar** en la pestaña **Actions** la ejecución exitosa del workflow.
7. **Validar** en Docker Hub la creación y publicación de las etiquetas (rama, tag y SHA).


---

# Reto Práctico 2

## Integración continua con **Jenkins** para construir una imagen Docker y publicarla en **Docker Hub**

### 1) Objetivo

* Automatizar la compilación del microservicio con Maven (o Gradle).
* Construir y etiquetar la imagen Docker.
* Publicar la imagen en Docker Hub desde Jenkins.

### 2) Prerrequisitos

* Contar con Jenkins operativo (controller + agente) con Docker disponible en el agente.
* Añadir el usuario `jenkins` al grupo `docker` en el agente y **reiniciar** sesión/servicio.
* Configurar herramientas en **Manage Jenkins → Tools**:

  * JDK (por ejemplo `JDK17`).
  * Maven (por ejemplo `M3`).
* Instalar plugins: *Pipeline*, *Git*, *Docker Pipeline*.
* Crear credenciales en **Manage Jenkins → Credentials**:

  * Tipo **Username with password** con ID `dockerhub-creds` (usuario y token de Docker Hub).

### 3) Estructura mínima del proyecto

```
.
├─ src/...
├─ pom.xml               # o build.gradle
├─ Dockerfile
└─ Jenkinsfile
```

### 4) Definir `Jenkinsfile` (Declarative Pipeline)

```groovy
pipeline {
  agent any

  environment {
    IMAGE_NAME = "demo-micro"
    DOCKERHUB_NAMESPACE = "tuusuario"         
    REGISTRY = "docker.io"
    JAVA_HOME = tool name: 'JDK17', type: 'hudson.model.JDK'
    MAVEN_HOME = tool name: 'M3', type: 'hudson.tasks.Maven$MavenInstallation'
    PATH = "${JAVA_HOME}/bin:${MAVEN_HOME}/bin:${env.PATH}"
  }

  options {
    timestamps()
    ansiColor('xterm')
    disableConcurrentBuilds()
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build JAR') {
      steps {
        sh 'mvn -B -DskipTests clean package'
      }
      post {
        success {
          archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
        }
      }
    }

    stage('Build & Push Image') {
      steps {
        script {
          def tag = env.BUILD_NUMBER
          def image = docker.build("${DOCKERHUB_NAMESPACE}/${IMAGE_NAME}:${tag}")
          docker.withRegistry("https://${REGISTRY}", 'dockerhub-creds') {
            image.push()
            image.push('latest')
          }
        }
      }
    }
  }

  post {
    success {
      echo "Imagen publicada: ${env.REGISTRY}/${DOCKERHUB_NAMESPACE}/${IMAGE_NAME}:${env.BUILD_NUMBER}"
    }
    failure {
      echo "Build fallido. Revisar logs."
    }
  }
}
```

### Resumen

1. **Instalar** Docker en el agente de Jenkins y **verificar** su disponibilidad (`docker --version`).
2. **Añadir** el usuario de Jenkins al grupo `docker` y **reiniciar** el servicio si corresponde.
3. **Configurar** JDK y Maven en **Manage Jenkins → Tools**.
4. **Crear** credenciales `dockerhub-creds` con usuario y token de Docker Hub.
5. **Crear** el `Jenkinsfile` en la raíz del repositorio.
6. **Crear** un pipeline multibranch o simple que apunte al repositorio.
7. **Ejecutar** el pipeline y **verificar** la publicación en Docker Hub.


---

# Reto Práctico 3

## Despliegue de un microservicio en **Kubernetes local (k3s)** con **Deployment** y **Service**

### 1) Objetivo

* Desplegar el microservicio empaquetado como imagen Docker en un clúster k3s.
* Exponer el servicio mediante `Service` tipo `NodePort`.

### 2) Prerrequisitos

* Instalar k3s en el entorno local.

  * Ejecutar: `curl -sfL https://get.k3s.io | sh -`
* Verificar acceso con `kubectl get nodes`.
* Contar con una imagen publicada en Docker Hub (por ejemplo `docker.io/<usuario>/demo-micro:latest`).

### 3) Estructura de manifiestos

```
k8s/
├─ namespace.yaml
├─ deployment.yaml
└─ service.yaml
```

### 4) Definir `k8s/namespace.yaml`

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: demo
```

### 5) Definir `k8s/deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-micro
  namespace: demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo-micro
  template:
    metadata:
      labels:
        app: demo-micro
    spec:
      containers:
        - name: app
          image: docker.io/tuusuario/demo-micro:latest
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 8080
          env:
            - name: JAVA_TOOL_OPTIONS
              value: "-XX:MaxRAMPercentage=75.0"
          readinessProbe:
            httpGet:
              path: /actuator/health
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /actuator/health
              port: 8080
            initialDelaySeconds: 30
            periodSeconds: 20
          resources:
            requests:
              cpu: 100m
              memory: 256Mi
            limits:
              cpu: 500m
              memory: 512Mi
      # Para repositorios privados, habilitar:
      # imagePullSecrets:
      #   - name: regcred
```

> En caso de no contar con `/actuator/health`, ajustar el `path` a `/` o al endpoint disponible.

### 6) Definir `k8s/service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: demo-micro
  namespace: demo
spec:
  type: NodePort
  selector:
    app: demo-micro
  ports:
    - name: http
      port: 80
      targetPort: 8080
      nodePort: 30080
```

### Resumen

1. **Crear** el namespace: `kubectl apply -f k8s/namespace.yaml`.
2. (Opcional, para imágenes privadas) **Crear** el `imagePullSecret`:

   ```bash
   kubectl create secret docker-registry regcred \
     --docker-server=docker.io \
     --docker-username=<usuario> \
     --docker-password='<token>' \
     --docker-email='<correo>' \
     -n demo
   ```

   y **referenciarlo** en `deployment.yaml` (sección `imagePullSecrets`).
3. **Aplicar** el `Deployment`: `kubectl apply -f k8s/deployment.yaml`.
4. **Aplicar** el `Service`: `kubectl apply -f k8s/service.yaml`.
5. **Verificar** recursos: `kubectl get deploy,po,svc -n demo`.
6. **Acceder** al servicio:

   * **NodePort**: `http://<IP_DEL_NODO>:30080`.
   * **Port-forward** (alternativa): `kubectl -n demo port-forward svc/demo-micro 8080:80` y acceder a `http://localhost:8080`.


