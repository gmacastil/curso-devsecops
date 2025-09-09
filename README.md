# Curso DevSecOps

---

## **Módulo 1: Fundamentos de DevSecOps**

### 1.1 DevOps vs. DevSecOps

**DevOps** es una filosofía de desarrollo de software que busca romper los silos entre **desarrollo (Dev)** y **operaciones (Ops)**. Se centra en la **colaboración**, la **automatización** y la **entrega continua**.
**DevSecOps**, en cambio, introduce el tercer pilar: **Seguridad (Sec)**. El principio central es que la seguridad debe estar **integrada en todo el ciclo de vida del software (SDLC)**, desde la planificación hasta la operación, y no añadirse al final.

* **DevOps tradicional:** entrega rápida de software, pero con riesgo de pasar vulnerabilidades a producción.
* **DevSecOps:** agrega controles de seguridad automatizados y prácticas seguras sin sacrificar velocidad.

**Ejemplo real:**
Un equipo DevOps lanza microservicios en Kubernetes. Sin DevSecOps, la revisión de seguridad ocurre al final y se detectan fallos en producción. Con DevSecOps, se incluyen análisis automáticos de código, escaneo de imágenes Docker y validaciones de configuración antes del despliegue.

---

### 1.2 Shift-Left Security

“**Shift-left**” significa mover las prácticas de seguridad **a la izquierda del pipeline**, es decir, hacia etapas más tempranas.
Esto reduce **costos** (arreglar un bug en producción es hasta 100x más caro que hacerlo en desarrollo) y mejora la **resiliencia** del software.

**Prácticas comunes:**

* Revisiones de código seguras.
* Análisis SAST en cada commit.
* Escaneo de dependencias al instalar librerías.
* Pruebas automatizadas de seguridad dentro del pipeline CI/CD.

---

### 1.3 Personas, Procesos y Tecnología

DevSecOps no es solo herramientas. Involucra:

* **Personas:** desarrolladores, testers, ingenieros de seguridad y operaciones trabajando en conjunto.
* **Procesos:** integración de prácticas seguras en metodologías ágiles, Scrum o Kanban.
* **Tecnología:** herramientas que soportan SAST, DAST, IaC y monitoreo continuo.

**Ejemplo:** Un banco crea un “Security Champion” en cada squad ágil para asegurar que las decisiones técnicas incluyan seguridad.

**Referencias:**

* OWASP DevSecOps Project: [https://owasp.org/www-project-devsecops/](https://owasp.org/www-project-devsecops/)
* NIST SP 800-218 (SSDF): [NIST Secure Software Development Framework](https://csrc.nist.gov/publications/detail/sp/800-218/final)

---

## **Módulo 2: Calidad de Código y SonarQube**

### 2.1 Análisis Estático de Código (SAST)

SAST es una técnica que analiza el **código fuente, bytecode o binarios** en busca de vulnerabilidades y errores sin necesidad de ejecutar el programa.
SonarQube implementa SAST de forma continua, ayudando a detectar:

* **Bugs lógicos:** errores que pueden romper la aplicación.
* **Vulnerabilidades:** SQL Injection, XSS, malas configuraciones de autenticación.
* **Code Smells:** prácticas de programación que degradan la mantenibilidad.

---

### 2.2 Deuda Técnica y Quality Gates

La **deuda técnica** es el costo futuro de mantener o corregir un código escrito de forma rápida o incorrecta.
SonarQube mide esta deuda en horas/días de trabajo necesarios para arreglarla.
Los **Quality Gates** son políticas que definen el nivel mínimo aceptable de calidad (ej. “no más de 3% de duplicaciones y cobertura de tests > 80%”).

**Ejemplo:** Un equipo establece que ningún merge será aceptado si hay vulnerabilidades críticas detectadas por SonarQube.

---

### 2.3 Integración con CI/CD

SonarQube se integra con herramientas de CI/CD como Jenkins, GitHub Actions y Azure DevOps. Cada commit puede activar un análisis que genera un reporte automático.

**Ejemplo práctico:**

* Un desarrollador hace un push a GitHub.
* Jenkins activa un pipeline.
* El pipeline ejecuta pruebas + SonarQube.
* Si SonarQube detecta un fallo en las reglas, el pipeline falla y el código no pasa a producción.

**Referencias:**

* SonarQube Documentation: [https://docs.sonarqube.org](https://docs.sonarqube.org)
* OWASP Code Review Guide: [https://owasp.org/www-project-code-review/](https://owasp.org/www-project-code-review/)

---

## **Módulo 3: CI/CD con Jenkins**

### 3.1 Jenkins Fundamentals

Jenkins es una herramienta open-source que automatiza procesos de **Integración Continua (CI)** y **Entrega Continua (CD)**.
Su arquitectura se basa en:

* **Master/Controller:** coordina las tareas.
* **Agents:** ejecutan los builds.
* **Pipelines:** definiciones de flujos en código (`Jenkinsfile`).

---

### 3.2 Pipelines como Código

Los pipelines definen las etapas del SDLC en forma de código. Existen dos tipos:

* **Declarative Pipelines:** sintaxis más simple, ideal para principiantes.
* **Scripted Pipelines:** más flexibles, permiten lógica avanzada en Groovy.

**Ejemplo de Pipeline Declarativo:**

```groovy
pipeline {
  agent any
  stages {
    stage('Build') {
      steps {
        sh 'mvn clean install'
      }
    }
    stage('Test') {
      steps {
        sh 'mvn test'
      }
    }
    stage('Security Scan') {
      steps {
        sh 'sonar-scanner'
      }
    }
  }
}
```

---

### 3.3 Seguridad en Jenkins

Jenkins debe configurarse con buenas prácticas:

* **RBAC (Role-Based Access Control):** control granular de permisos.
* **Plugins seguros:** evitar instalar plugins sin soporte.
* **Agentes seguros:** aislamiento de entornos de ejecución.
* **TLS/SSL:** para proteger comunicaciones.

**Caso real:**
Un ataque común es la explotación de plugins inseguros. Por eso se recomienda auditar periódicamente los plugins instalados.

**Referencias:**

* Jenkins Documentation: [https://www.jenkins.io/doc/](https://www.jenkins.io/doc/)
* “Continuous Delivery” – Jez Humble & David Farley

---

👉 Aquí ya tienes los tres primeros módulos en **modo manual detallado**.
¿Quieres que siga desarrollando el **resto de los módulos (4 a 10)** con este mismo nivel de detalle para que tengas un **manual completo del curso**?

Perfecto, Alex 🙌. Entonces continúo con los **Módulos 4 a 10** con el mismo nivel de detalle extendido, de manera que tengas un **manual completo tipo memorias de curso**.

---

## **Módulo 4: Entrega Continua y Gestión de Configuración**

### 4.1 Entrega Continua (CD)

La **Entrega Continua (CD)** es la práctica de automatizar no solo la construcción y prueba del software (CI), sino también el despliegue en entornos intermedios (staging, preproducción, testing).
El objetivo es que cualquier versión del software esté **lista para ir a producción en cualquier momento**.

**Beneficios:**

* Reduce el tiempo entre el desarrollo y la entrega de valor al usuario.
* Minimiza riesgos porque los cambios son pequeños y frecuentes.
* Facilita rollback en caso de error.

---

### 4.2 Ansible – Gestión de Configuración

**Ansible** es una herramienta de **automatización de configuración**. Permite describir el estado deseado de servidores, aplicaciones y servicios mediante **playbooks en YAML**.

**Características:**

* Agentless (no necesita agentes en los servidores).
* Integración con Docker y Kubernetes.
* Escalable y fácil de usar.

**Ejemplo:** Instalar Apache en múltiples servidores:

```yaml
- hosts: webservers
  tasks:
    - name: instalar apache
      apt:
        name: apache2
        state: present
```

---

### 4.3 Terraform – Infraestructura como Código (IaC)

**Terraform** permite definir la infraestructura (redes, servidores, bases de datos, balanceadores) como código declarativo.
Soporta múltiples proveedores cloud (AWS, Azure, GCP).

**Ventajas:**

* Versionamiento de la infraestructura.
* Validación de seguridad en pipelines.
* Reutilización de módulos.

---

### 4.4 Estrategias de Despliegue

* **Blue-Green Deployment:** dos entornos idénticos; uno activo, otro en espera. Permite switchear tráfico sin downtime.
* **Canary Releases:** liberar la nueva versión a un pequeño porcentaje de usuarios para evaluar impacto.
* **Rolling Updates:** reemplazo progresivo de instancias sin afectar disponibilidad.

**Referencias:**

* Terraform Docs: [https://developer.hashicorp.com/terraform/docs](https://developer.hashicorp.com/terraform/docs)
* Ansible Docs: [https://docs.ansible.com](https://docs.ansible.com)
* Martin Fowler – Continuous Delivery Patterns

---

## **Módulo 5: Docker y Seguridad en Contenedores**

### 5.1 Fundamentos de Docker

Docker permite crear **contenedores ligeros y portables**. Un contenedor incluye aplicación + dependencias, asegurando que funcione igual en cualquier entorno.

**Docker vs. VM:**

* VM → incluye un SO completo, más pesado.
* Docker → comparte kernel del host, más eficiente.

---

### 5.2 Seguridad de Contenedores

**Amenazas comunes:**

* Imágenes con vulnerabilidades conocidas.
* Mala gestión de secretos (ej. passwords en Dockerfile).
* Contenedores con permisos excesivos.

**Buenas prácticas:**

* Usar imágenes oficiales y firmadas.
* Escanear imágenes (Trivy, Clair).
* Aplicar runtime security (AppArmor, SELinux, seccomp).
* Usar gestores de secretos (HashiCorp Vault, Kubernetes Secrets).

---

### 5.3 Supply Chain Security

Los ataques a la cadena de suministro buscan comprometer librerías, imágenes o dependencias externas. Ejemplos: SolarWinds, Log4j.
DevSecOps incluye controles para validar la procedencia de los artefactos y evitar dependencias maliciosas.

**Referencias:**

* Docker Security Docs: [https://docs.docker.com/engine/security/](https://docs.docker.com/engine/security/)
* OWASP Docker Security Project

---

## **Módulo 6: GitHub Actions y Automatización de Workflows**

### 6.1 Fundamentos de GitHub Actions

GitHub Actions es el sistema de **CI/CD nativo de GitHub**.
Se definen **workflows en YAML** que responden a eventos (ej. un push o PR).

**Componentes:**

* **Workflows:** procesos completos.
* **Jobs:** colecciones de pasos.
* **Steps:** comandos individuales.
* **Runners:** máquinas donde se ejecutan los jobs.

---

### 6.2 Seguridad en GitHub Actions

**Buenas prácticas:**

* Usar **secrets** para credenciales.
* Configurar **branch protection** (no merge sin aprobación).
* OIDC para autenticación segura con nubes.
* Usar actions confiables del marketplace.

---

### 6.3 Integración con Herramientas de Seguridad

* Escaneo de dependencias (Dependabot).
* Integración con SonarQube para análisis estático.
* Ejecución de SAST/DAST en cada PR.

**Referencias:**

* GitHub Actions Docs: [https://docs.github.com/en/actions](https://docs.github.com/en/actions)
* GitHub Security Blog

---

## **Módulo 7: Seguridad de Datos y Protocolos de Red**

### 7.1 Principios CIA

* **Confidencialidad:** proteger datos de accesos no autorizados (cifrado AES, TLS).
* **Integridad:** garantizar que los datos no sean alterados (hashes SHA-256, firmas digitales).
* **Disponibilidad:** asegurar acceso oportuno a los datos (redundancia, balanceo de carga).

---

### 7.2 Protocolos Seguros

* **HTTPS (TLS):** protege tráfico web.
* **SSH:** conexión segura por clave pública/privada.
* **SFTP vs FTP:** transferencia segura de archivos.
* **DNSSEC:** evita ataques de DNS spoofing.

**Caso real:** Implementar mTLS entre microservicios para autenticar clientes y servidores de forma bidireccional.

**Referencias:**

* RFC 5280 – X.509 Certificates
* OWASP Cryptography Cheat Sheet

---

## **Módulo 8: Scripting y Automatización**

### 8.1 Automatización con Bash y Python

El scripting permite crear **herramientas rápidas y personalizadas** para automatizar tareas de seguridad y despliegue.

**Ejemplos de uso:**

* Análisis de logs de Apache/Nginx en busca de ataques.
* Automatización de comprobaciones de cumplimiento (compliance).
* Integración con APIs de herramientas de seguridad.

---

### 8.2 Ejemplo en Python

Script para detectar intentos de fuerza bruta en logs:

```python
import re
with open("auth.log") as f:
    for line in f:
        if "Failed password" in line:
            print(line.strip())
```

---

### 8.3 Casos de Uso

* **Automatización de compliance checks**: validar que todas las instancias en AWS tengan discos cifrados.
* **Threat detection:** alertar de conexiones sospechosas.
* **Reportes:** generar informes de seguridad automáticamente.

**Referencias:**

* OWASP Cheat Sheet Series
* Python Security Best Practices

---

## **Módulo 9: Integraciones Avanzadas y AI en DevSecOps**

### 9.1 Integración Multi-Cloud

Cada proveedor cloud ofrece herramientas nativas de seguridad:

* **AWS:** IAM, Security Hub.
* **Azure:** Security Center, Defender.
* **GCP:** Security Command Center.

El reto es **gestionar seguridad de forma unificada en entornos híbridos o multi-cloud**.

---

### 9.2 Jenkins + SonarQube

Integración muy común:

* Jenkins ejecuta pipelines.
* SonarQube analiza el código.
* Los resultados determinan si el pipeline sigue o se detiene.

---

### 9.3 AI en DevSecOps

La **Inteligencia Artificial** se aplica para:

* Detección de anomalías en logs.
* Análisis automático de commits sospechosos.
* Predicción de vulnerabilidades.

**Ejemplo real:** GitHub Copilot detecta patrones de código inseguros y sugiere correcciones.

**Referencias:**

* “AI in DevSecOps” – H. Mansoori
* Gartner AIOps

---

## **Módulo 10: Testing Avanzado y Observabilidad**

### 10.1 Testing de Seguridad

* **Unit testing con enfoque de seguridad:** validar entradas/salidas seguras.
* **Integration testing:** asegurar APIs contra inyecciones.
* **DAST (Dynamic Application Security Testing):** probar apps en ejecución contra ataques.
* **Performance testing con métricas de seguridad:** pruebas de carga + simulación de ataques.

---

### 10.2 Observabilidad y Monitoreo

La observabilidad combina **logs, métricas y trazas distribuidas** para entender el estado de sistemas en tiempo real.
En DevSecOps, se conecta con **SIEMs (ej. Splunk, ELK, Wazuh)** para:

* Detectar incidentes.
* Generar alertas automáticas.
* Coordinar respuesta a incidentes.

---

### 10.3 Ejemplo de Pipeline Seguro

1. Jenkins ejecuta pruebas unitarias.
2. SonarQube analiza código.
3. OWASP ZAP hace DAST en staging.
4. Los resultados se envían a Jira como tickets.
5. Logs de producción se integran en un SIEM para detección de intrusiones.

**Referencias:**

* OWASP Testing Guide v4
* NIST Cybersecurity Framework




