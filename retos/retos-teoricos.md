# 📘 Reto Teórico 1: Fundamentos de DevOps y CI/CD

1. ¿Cuál es el principal objetivo de la cultura DevOps?

   * A) Eliminar el rol de operaciones en los proyectos
   * B) Aumentar la burocracia en los procesos
   * C) Fomentar colaboración, automatización y entrega continua (Respuesta correcta)
   * D) Sustituir todas las pruebas manuales por automáticas

   **Explicación**: DevOps busca unir desarrollo y operaciones para mejorar la velocidad, calidad y colaboración en la entrega de software.
   **Puntaje**: 10

---

2. ¿Qué significa Integración Continua (CI)?

   * A) Crear entornos de producción idénticos
   * B) Fusionar código frecuentemente y validarlo con pruebas automáticas (Respuesta correcta)
   * C) Migrar código a la nube manualmente
   * D) Actualizar la infraestructura en caliente

   **Explicación**: CI consiste en integrar cambios de código de forma frecuente en un repositorio compartido, ejecutando pruebas automáticas para detectar errores pronto.
   **Puntaje**: 10

---

3. ¿Qué significa Entrega Continua (CD)?

   * A) Publicar cambios directamente en producción sin validación
   * B) Automatizar construcción, pruebas y despliegues hasta entornos intermedios (Respuesta correcta)
   * C) Ejecutar únicamente pruebas manuales en QA
   * D) Actualizar dependencias automáticamente

   **Explicación**: La entrega continua asegura que el software esté siempre listo para desplegarse en producción gracias a pipelines automatizados.
   **Puntaje**: 10

---

4. ¿Qué práctica es clave en DevOps para reducir errores humanos en despliegues?

   * A) Configuración manual de servidores
   * B) Automatización con pipelines de CI/CD (Respuesta correcta)
   * C) Aprobaciones manuales en cada commit
   * D) Testing solo al final del proyecto

   **Explicación**: Los pipelines automatizan compilación, pruebas y despliegues, reduciendo la intervención manual y los riesgos.
   **Puntaje**: 10

---

5. ¿Qué herramienta es comúnmente usada para orquestar pipelines en DevOps?

   * A) Photoshop
   * B) Jenkins (Respuesta correcta)
   * C) Excel
   * D) Figma

   **Explicación**: Jenkins es una herramienta popular de CI/CD que permite orquestar pipelines declarativos y automatizar procesos.
   **Puntaje**: 10

---

6. ¿Cuál es la ventaja de usar pruebas automatizadas en DevOps?

   * A) Eliminar la necesidad de QA
   * B) Reducir tiempos de validación y detectar errores temprano (Respuesta correcta)
   * C) Evitar la integración continua
   * D) Sustituir documentación técnica

   **Explicación**: El testing automatizado acelera el ciclo de feedback y asegura calidad constante en cada cambio.
   **Puntaje**: 10

---

7. ¿Qué significa “Pipeline como Código” en DevOps?

   * A) Definir pipelines mediante interfaces gráficas
   * B) Describir los pasos de CI/CD en archivos versionables (Respuesta correcta)
   * C) Automatizar pruebas sin repositorios
   * D) Crear scripts manuales para cada ejecución

   **Explicación**: Los pipelines como código permiten definir procesos en YAML o Groovy, versionarlos y reutilizarlos en proyectos.
   **Puntaje**: 10

---

8. ¿Cuál es un ejemplo de herramienta para gestionar infraestructura como código (IaC)?

   * A) Terraform (Respuesta correcta)
   * B) Slack
   * C) Jira
   * D) Postman

   **Explicación**: Terraform permite describir servidores, redes y servicios como código, facilitando despliegues reproducibles y auditables.
   **Puntaje**: 10

---

9. ¿Qué tipo de pruebas se realizan en la etapa de integración continua?

   * A) Únicamente pruebas de carga
   * B) Unitarias y de integración (Respuesta correcta)
   * C) Exclusivamente pruebas manuales
   * D) Solo auditorías de seguridad

   **Explicación**: En CI, lo más común es ejecutar pruebas unitarias y de integración para validar cambios de manera temprana.
   **Puntaje**: 10

---

10. ¿Qué servicio de repositorios incluye un sistema nativo de CI/CD?

    * A) Google Docs
    * B) GitHub con GitHub Actions (Respuesta correcta)
    * C) Trello
    * D) Dropbox

    **Explicación**: GitHub ofrece GitHub Actions, un sistema nativo de CI/CD que permite ejecutar workflows automatizados en cada commit o PR.
    **Puntaje**: 10

---

# 📘 Reto Teórico 2: Calidad de Código y SonarQube

1. ¿Qué significa SAST?

   * A) Static Application Security Testing (Respuesta correcta)
   * B) Secure Application Source Tracking
   * C) Software Analysis for Secure Testing
   * D) Security Automated Scanning Tool

   **Explicación**: SAST analiza código fuente o bytecode en busca de vulnerabilidades.
   **Puntaje**: 10

2. ¿Qué detecta SonarQube en el código?

   * A) Vulnerabilidades, bugs y code smells (Respuesta correcta)
   * B) Exclusivamente errores de compilación
   * C) Únicamente fallos de infraestructura
   * D) Solo métricas de rendimiento

   **Explicación**: SonarQube evalúa vulnerabilidades, errores lógicos y prácticas de mala calidad.
   **Puntaje**: 10

3. ¿Qué es deuda técnica?

   * A) Errores de seguridad en producción
   * B) Coste de corregir decisiones técnicas rápidas (Respuesta correcta)
   * C) Errores financieros en gestión de proyectos
   * D) Tiempo perdido en testing

   **Explicación**: La deuda técnica es el trabajo pendiente por implementar soluciones correctas y sostenibles.
   **Puntaje**: 10

4. ¿Qué hace un Quality Gate?

   * A) Aprobar despliegues manualmente
   * B) Validar que el código cumple métricas mínimas de calidad (Respuesta correcta)
   * C) Medir el rendimiento en producción
   * D) Ejecutar scripts de auditoría

   **Explicación**: Quality Gates definen políticas de calidad y seguridad para que un merge sea aceptado.
   **Puntaje**: 10

5. ¿Qué práctica evita introducir vulnerabilidades en dependencias externas?

   * A) Revisiones de código manual
   * B) Escaneo automático de librerías (Respuesta correcta)
   * C) Testing funcional
   * D) Actualización de hardware

   **Explicación**: El escaneo de dependencias permite detectar librerías con vulnerabilidades conocidas.
   **Puntaje**: 10

6. ¿Qué tipo de pipeline se recomienda para SonarQube?

   * A) Integración manual al final
   * B) Integración continua en cada commit (Respuesta correcta)
   * C) Ejecución mensual de análisis
   * D) Solo en producción

   **Explicación**: Integrar SonarQube en CI/CD asegura calidad constante en cada cambio.
   **Puntaje**: 10

7. ¿Qué son code smells?

   * A) Errores de compilación
   * B) Malas prácticas que afectan mantenibilidad (Respuesta correcta)
   * C) Vulnerabilidades críticas
   * D) Problemas de infraestructura

   **Explicación**: Code smells no son fallos críticos, pero deterioran la calidad del código.
   **Puntaje**: 10

8. ¿Qué herramienta se puede integrar con SonarQube en un pipeline?

   * A) Jenkins (Respuesta correcta)
   * B) Docker únicamente
   * C) Terraform
   * D) Wireshark

   **Explicación**: Jenkins es común para ejecutar pipelines con análisis de SonarQube.
   **Puntaje**: 10

9. ¿Qué ocurre si SonarQube detecta vulnerabilidades críticas en un merge?

   * A) El merge falla y no pasa a producción (Respuesta correcta)
   * B) Se acepta con advertencias
   * C) Se ejecuta solo en staging
   * D) No afecta el pipeline

   **Explicación**: Los Quality Gates pueden bloquear automáticamente el avance del código.
   **Puntaje**: 10

10. ¿Qué guía de OWASP es relevante para revisión de código seguro?

    * A) OWASP Code Review Guide (Respuesta correcta)
    * B) OWASP Testing Guide
    * C) OWASP ASVS
    * D) OWASP SAMM

    **Explicación**: La OWASP Code Review Guide da lineamientos de revisiones seguras de código.
    **Puntaje**: 10

---

# 📘 Reto Teórico 3: Seguridad en Contenedores y CI/CD

1. ¿Qué diferencia principal hay entre un contenedor Docker y una máquina virtual?

   * A) Docker incluye un SO completo
   * B) Docker comparte el kernel del host (Respuesta correcta)
   * C) Docker no es portable
   * D) VM usa menos recursos

   **Explicación**: Docker es más ligero porque comparte el kernel del sistema operativo host.
   **Puntaje**: 10

2. ¿Qué herramienta se usa para escaneo de imágenes Docker?

   * A) Jenkins
   * B) Trivy (Respuesta correcta)
   * C) Terraform
   * D) GitHub Actions

   **Explicación**: Trivy es una herramienta popular para detectar vulnerabilidades en imágenes.
   **Puntaje**: 10

3. ¿Qué es un ataque a la cadena de suministro (supply chain)?

   * A) Explotar fallos en hardware
   * B) Comprometer dependencias externas como librerías o imágenes (Respuesta correcta)
   * C) Atacar la red interna
   * D) Escanear puertos de servidores

   **Explicación**: Los ataques supply chain comprometen componentes externos como en el caso de Log4j.
   **Puntaje**: 10

4. ¿Qué es un despliegue Blue-Green?

   * A) Actualizar instancias de forma progresiva
   * B) Mantener dos entornos idénticos, uno activo y otro en espera (Respuesta correcta)
   * C) Entregar a un subconjunto de usuarios
   * D) Ejecutar despliegues sin balanceo

   **Explicación**: En Blue-Green, se cambia el tráfico entre dos entornos idénticos sin downtime.
   **Puntaje**: 10

5. ¿Qué tipo de despliegue entrega la nueva versión solo a un porcentaje de usuarios?

   * A) Blue-Green
   * B) Rolling Updates
   * C) Canary Releases (Respuesta correcta)
   * D) Full Deploy

   **Explicación**: Los despliegues canary minimizan riesgos exponiendo la versión a pocos usuarios.
   **Puntaje**: 10

6. ¿Qué protocolo asegura tráfico web en DevSecOps?

   * A) FTP
   * B) HTTP
   * C) HTTPS/TLS (Respuesta correcta)
   * D) Telnet

   **Explicación**: HTTPS con TLS protege la confidencialidad e integridad de las comunicaciones.
   **Puntaje**: 10

7. ¿Qué herramienta se usa para IaC (Infraestructura como Código)?

   * A) Jenkins
   * B) Terraform (Respuesta correcta)
   * C) Docker
   * D) Wireshark

   **Explicación**: Terraform permite describir infraestructura en código declarativo.
   **Puntaje**: 10

8. ¿Qué significa RBAC en Jenkins?

   * A) Role-Based Access Control (Respuesta correcta)
   * B) Remote Build Automation Configuration
   * C) Repository Based Access Control
   * D) Runtime Binary Authentication

   **Explicación**: RBAC otorga permisos granulares en Jenkins según roles.
   **Puntaje**: 10

9. ¿Qué práctica evita credenciales inseguras en Docker?

   * A) Guardarlas en el Dockerfile
   * B) Usar gestores de secretos como Vault (Respuesta correcta)
   * C) Compartirlas en repositorios
   * D) Definirlas como variables de entorno públicas

   **Explicación**: Los gestores de secretos permiten manejar credenciales de manera segura.
   **Puntaje**: 10

10. ¿Qué herramienta OWASP se usa para DAST?

    * A) SonarQube
    * B) Trivy
    * C) OWASP ZAP (Respuesta correcta)
    * D) Terraform

    **Explicación**: OWASP ZAP permite pruebas dinámicas de seguridad en aplicaciones en ejecución.
    **Puntaje**: 10



