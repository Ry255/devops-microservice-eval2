# Evaluación Final Transversal (EFT) - Ingeniería DevOps

**Estudiante:** Cristobal Emir Sanhueza Fernandez
**Sección:** 801D
**Repositorio:** https://github.com/Ry255/devops-microservice-eval2

## 📖 Descripción del Proyecto
Este repositorio contiene la entrega final para la asignatura Ingeniería DevOps. A lo largo del semestre, el proyecto evolucionó desde un microservicio básico con despliegue en EC2 (EP2) hasta una arquitectura completa de microservicios (frontend + 2 backends) orquestada en **AWS ECS (Fargate)**, con un pipeline de CI/CD totalmente automatizado utilizando **GitHub Actions**, **Docker Hub** y prácticas de seguridad.

## 🛠️ Tecnologías y Herramientas Utilizadas
- **Lenguaje:** Python 3.11 (FastAPI)
- **Contenedores:** Docker y Docker Hub
- **CI/CD:** GitHub Actions
- **Pruebas:** PyTest y Smoke Tests (Pruebas de aceptación)
- **Análisis de Calidad/Seguridad:** SonarCloud y Dependabot
- **Nube:** AWS (ECS Fargate, CloudWatch)
- **Control de Versiones:** Git / GitHub

## 🌿 Estrategia de Branching
Para asegurar la trazabilidad y colaboración, se implementó un flujo tipo Git Flow:
| Rama | Propósito |
|------|-----------|
| `main` | Código en producción. Solo recibe merges desde `develop` o `hotfix/*`. Dispara el despliegue automático. |
| `develop` | Rama de integración. Recibe las `feature/*`. Dispara la construcción y subida de imágenes a Docker Hub. |
| `feature/*` | Nuevas características (ej. `feature/add-microservices-dockerfiles`). Se mergean a `develop` vía Pull Request. |
| `hotfix/*` | Correcciones urgentes. Se crean desde `main` y se mergean vía PR. |

**Convención de Commits:** `feat:`, `fix:`, `ci:`, `docs:`, `hotfix:`.

## ⚙️ Arquitectura del Pipeline CI/CD
El pipeline (`.github/workflows/pipeline.yml`) se activa con cada `push` a `main` y `develop`, y con cada Pull Request a `main`. Consta de los siguientes trabajos (jobs):

1. **Build & Test (IE1, IE2):** Instala dependencias de Python, ejecuta pruebas unitarias con `pytest` y construye la imagen Docker base.
2. **Security & Quality (IE3, IE8):** Ejecuta análisis estático con SonarCloud. *(Nota: Configurado con `continue-on-error: true` para no bloquear el flujo si el servidor de Sonar falla).*
3. **Push to Docker Hub (IE6, IE7):** Si las pruebas pasan, construye y publica las imágenes del `frontend` y los dos `backends` (`rygamer25/frontend:latest`, etc.) en Docker Hub.
4. **Deploy to AWS ECS (IE9, IE10):** Se conecta a AWS usando credenciales seguras (GitHub Secrets) y actualiza los servicios en el clúster de ECS (`doy0101-ecs`) forzando un nuevo despliegue.
5. **Prueba de Aceptación (IE13):** Ejecuta un `curl` al frontend desplegado para verificar que la aplicación esté viva (Health Check) antes de dar el pipeline por exitoso.

## 📦 Orquestación de Contenedores (IE10)
Se utilizó **AWS ECS con AWS Fargate**. Se definieron 3 tareas (Task Definitions) para el frontend y los dos backends, desplegadas en un clúster llamado `doy0101-ecs`.

*Nota técnica:* Debido a restricciones de políticas IAM impuestas por el entorno de AWS Academy Learner Lab (bloqueo de `servicediscovery:CreatePrivateDnsNamespace`), **no fue posible implementar ECS Service Connect**. Como alternativa, los servicios se comunican internamente utilizando las IPs privadas asignadas por la VPC y las reglas del Security Group (`microservicios-sg`).

## 📊 Monitoreo y Métricas (IE11, IE12)
Se habilitó **Amazon CloudWatch Container Insights** en el clúster de ECS. Esto permite recolectar métricas de CPU, Memoria y tráfico de red (NetworkRxBytes/TxBytes) de los contenedores.
*(Para la demostración de Dashboards, se utilizan las capturas de pantalla generadas en la Actividad 3.2, donde se configuró un panel detallado con métricas de infraestructura y tráfico).*

## 🚀 Cómo probar el servicio
*(Nota: El pipeline está automatizado. Una vez que ECS levanta las tareas, se puede acceder a la IP pública del frontend).*
- **Endpoint:** `http://<IP_PUBLICA_FRONTEND>:5000/`

---

## 🤖 Declaración de Uso de Inteligencia Artificial

De acuerdo con las indicaciones de la evaluación, declaro el uso de herramientas de IA de la siguiente manera:

*   **Herramientas utilizadas:** ChatGPT (Modelo de Lenguaje).
*   **Aplicación:** La IA fue utilizada como apoyo para la estructuración inicial del pipeline en formato YAML, la resolución de errores de configuración (ej. transición a `sonarqube-scan-action@v6`) y la redacción de la estructura de este documento README.
*   **Validación:** Todo el código y comandos sugeridos por la IA fueron revisados, probados y validados en el entorno local y en la instancia EC2 por el estudiante.

---

## 💭 Reflexión Personal

**Mi aprendizaje:**
Debido a que realice este trabajo de manera individual fue complicado obligarme a aprender y evitar lo mas posible el uso de IA en el trabajo, aun asi me sorprendo a mi mismo de lo que realmente se y no se, debido a que no soy alguien que repase mucho a veces pienso que olvido lo que pasan en clases, pero despeus de estar haciendo un trabajo en poco tiempo vuelve todo lo pasado en clases y soy capaz de seguir por mi cuenta y agradezco que esta vez el push a GitHub no tuvo problemas a diferencia de fullstack II.

**Dificultades superadas:**
El mayor problema fue conectar mi GitHub a EC2, que habia olvidado agregar los puertos en los grupos de seguridad, despues un problema de pipeline con SornarCloud porque lo marcaba como obsoleta y creo muchas ramas (estan en el repositorio, pense en borrarlas porque se ve feo, pero por mostrar el error y dejar constancia las dejare), al final leyendo en si los errores y buscando el error en foros pude arreglarlo y que no pasara con los proximos push. 

**Conclusión:**
Me parece interesante lo que realice y lo que hemos visto en clases, la verdad las pestañas que tuve que abrir en GitHub como en secrets y actions son cosas que nunca toque en mi vida cuando abro un repositorio, es interesante ver lo mucho que se puede hacer ahi y las muchas cosas que puede almacenar un repositorio, espero poder aprender mas y dejar algun dia algo interesante con GitHub, como un mod para algun juego que requiera actualizaciones constantes por ejemplo.
