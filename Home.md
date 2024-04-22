# Proyecto Final 2
## Información del equipo
|Proyecto|Sport App|
|--------|---------|
|Grupo | 8|

|Integrante|Correo|Github|
|----------|------|------|
|Vladimir Alexander Yirsa Aperador |v.yirsa@uniandes.edu.co|alexyirsa|
|Andrés Eduardo Cárdenas Jaramillo |a.cardenasj@uniandes.edu.co|acardenasj|
|Juan Sebastián Sánchez López |js.sanchezl12@uniandes.edu.co|jsanchezl12|

### Gitflow
|Rama|Descripcion|
|----|-----------|
|main| Rama de produccion|
|qa| Rama de desarrollo|
|feature/[nombre caracteristico]| Rama de nuevo feature|
|fix/[nombre caracteristico]| Rama de arreglo de un bug|

```mermaid
graph TD;
    subgraph Características-Features
        A[Start] --> B[Crear rama feature/ABC]
        B --> C[Realizar nueva caracteristica]
        C --> D[Realizar PR a QA]
        D --> E[Se ejecutan los requisitos para: dev-dependencies, test, sonar]
        E --> F[Se mezcla el PR a QA]
    end
    subgraph Correcciones-Fix
        G[Start] --> H[Crear rama fix/XYZ]
        H --> I[Corregir bug]
        I --> J[Realizar PR a QA]
        J --> K[Se ejecutan los requisitos para: dev-dependencies, test, sonar]
        K --> L[Se mezcla el PR a QA]
    end
    subgraph Desarrollo - QA
        M[Start] --> N[Realizar PR a Main]
        N --> O[Se ejecutan los requisitos para: dev-dependencies, test, sonar]
        O --> P[Se mezcla el PR a Main]
    end
    subgraph Producción - Main
        Q[Start] --> R[Se Reciben cambios en rama por push]
        R --> S[Se Ejecuta el deploy hacia AWS ECS o S3]
    end

```

### Nomenclatura Repositorios
|Tipo de Repositorio| nomenclatura|
|-------------------|-------------|
|Pipelines Reusables|sa-pipeline|
|Frontend web|sa-front-web|
|Frontend movil|sa-front-movil|
|Micro Servicio Python|sa-ms-py-[Nombre MS]|
|Micro Servicio JS|sa-ms-js-[Nombre MS]|

<img width="1597" alt="image" src="https://github.com/MISO-4501-2024-G8/G8P2/assets/98674577/f8cff87b-6178-4639-b1aa-7a7888e13ca6">

### Repositorios

|ID|Nombre|Repositorio|Sonar|Descripcion|Tipo|URL Prod|
|--|------|----|-----------|-----------|--------|-----|
|1|sa-front-movil| [LINK](https://github.com/MISO-4501-2024-G8/sa-front-movil) | |Este repositorio contiene el desarrollo del front de movil| Front | NA |
|2|sa-front-web| [LINK](https://github.com/MISO-4501-2024-G8/sa-front-web)  | [SONAR LINK](https://sonarcloud.io/summary/overall?id=MISO-4501-2024-G8_sa-front-web) |Este repositorio contiene el desarrollo del front web | Front | [URL](https://d1jiuccttec78g.cloudfront.net)|
|3|sa-ms-js-registerlogin | [LINK](https://github.com/MISO-4501-2024-G8/sa-ms-js-registerlogin) | [SONAR LINK](https://sonarcloud.io/summary/overall?id=MISO-4501-2024-G8_sa-ms-js-registerlogin) |Microservicio desarrollado en javascript para el registro, login, y manejo de la sesion del usuario | Back |[URL](http://lb-ms-js-registerlogin-725391049.us-east-1.elb.amazonaws.com/health/status)|
|4|sa-ms-js-third-mngr| [LINK](https://github.com/MISO-4501-2024-G8/sa-ms-js-third-mngr) | [SONAR LINK](https://sonarcloud.io/summary/overall?id=MISO-4501-2024-G8_sa-ms-js-third-mngr)|Microservicio desarrollado en javascript para el manejo de Servicios de Terceros | Back |[URL](http://lb-ms-js-third-mngr-953349898.us-east-1.elb.amazonaws.com/health/status)|
|5|sa-ms-py-calendar-mngr| [LINK](https://github.com/MISO-4501-2024-G8/sa-ms-py-calendar-mngr) | [SONAR LINK](https://sonarcloud.io/summary/overall?id=MISO-4501-2024-G8_sa-ms-py-calendar-mngr) |Micro servicio desarrollado en python para el manejo de fechas y funcionamiento del calendario | Back | [URL](http://lb-ms-py-calendar-mngr-1269308635.us-east-1.elb.amazonaws.com/) |
|6|sa-ms-js-plan-mngr| [LINK](https://github.com/MISO-4501-2024-G8/sa-ms-js-plan-mngr) | [SONAR LINK](https://sonarcloud.io/summary/overall?id=MISO-4501-2024-G8_sa-ms-js-plan-mngr)|Microservicio desarrollado en javascript para el manejo de planes| Back | [URL](http://lb-ms-js-plan-mngr-887624549.us-east-1.elb.amazonaws.com/health/status) |
|7|sa-ms-py-training-mngr| [LINK](https://github.com/MISO-4501-2024-G8/sa-ms-py-training-mngr) | [SONAR LINK](https://sonarcloud.io/summary/overall?id=MISO-4501-2024-G8_sa-ms-py-training-mngr)| Microservicio desarrollado en python para el manejo del Plan Entrenamiento, Rutina de Alimentación y Rutina de Descanso y Definición situación critica | Back | [URL](http://lb-ms-py-training-mngr-157212315.us-east-1.elb.amazonaws.com/) |
|8| sa-ms-py-event-mngr| [LINK](https://github.com/MISO-4501-2024-G8/sa-ms-py-event-mngr) | [SONAR LINK](https://sonarcloud.io/summary/overall?id=MISO-4501-2024-G8_sa-ms-py-training-mngr)|Microservicio desarrollado en python para el manejo de Eventos | Back | [URL](http://lb-ms-py-event-mngr-1554215735.us-east-1.elb.amazonaws.com/) |
|9| sa-ms-py-route-mngr | [LINK](https://github.com/MISO-4501-2024-G8/sa-ms-py-route-mngr) | [SONAR LINK](https://sonarcloud.io/summary/overall?id=MISO-4501-2024-G8_sa-ms-py-route-mngr) |Microservicio desarrollado en python para el manejo de Rutas | Back | [URL](http://lb-ms-py-route-mngr-612557745.us-east-1.elb.amazonaws.com/) |
|10|sa-ms-py-session-mngr | [LINK](https://github.com/MISO-4501-2024-G8/sa-ms-py-session-mngr) | [SONAR LINK](https://sonarcloud.io/summary/overall?id=MISO-4501-2024-G8_sa-ms-py-session-mngr) | Microservicio desarrollado en python para el manejo de Sesion Deportiva, Registro de datos en tiempo real, Cumplimiento de Objetivos | Back | [URL](http://lb-ms-py-session-mngr-1869704813.us-east-1.elb.amazonaws.com/) |
|11|sa-ms-py-workout-mngr | [LINK](https://github.com/MISO-4501-2024-G8/sa-ms-py-workout-mngr) | [SONAR LINK](https://sonarcloud.io/summary/overall?id=MISO-4501-2024-G8_sa-ms-py-workout-mngr) |Microservicio desarrollado en Python para el manejo de Habitos Deportivos, Indicadores, Problemas Fisicos, Objetivos cumplidos, Indicadores de Salud | Back | [URL](http://lb-ms-py-workout-mngr-1790601522.us-east-1.elb.amazonaws.com/) |
|12|sa-ms-js-trainer-mngr| [LINK](https://github.com/MISO-4501-2024-G8/sa-ms-js-trainer-mngr) | [SONAR LINK](https://sonarcloud.io/summary/overall?id=MISO-4501-2024-G8_sa-ms-js-trainer-mngr)|Microservicio desarrollado en javascript para el manejo del Manager de Entrenador y Deportologo | Back | [URL](http://lb-ms-js-trainer-mngr-616768844.us-east-1.elb.amazonaws.com/health/status) |
|13|MISO_BD| [LINK](https://github.com/MISO-4501-2024-G8/MISO_DB) | |Base de datos del proyecto | DB | NA |
|14|sa-pipeline| [LINK](https://github.com/MISO-4501-2024-G8/sa-pipeline/tree/feature/UpdatePipelines)| | Pipelines del proyecto de integracion y de deploy | Pipeline  | NA |
|15|automation-testingE2E|[LINK](https://github.com/MISO-4501-2024-G8/automation-testingE2E)||Repo de automatizacion E2E | Pruebas Automatizadas | NA |
