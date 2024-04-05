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
|ID|Nombre|Tipo|Descripcion|Repositorio|URL Prod|
|--|------|----|-----------|-----------|--------|
|1|sa-front-movil| Front | Este repositorio contiene el desarrollo del front de movil| [LINK](https://github.com/MISO-4501-2024-G8/sa-front-movil) | NA |
|2|sa-front-web| Front | Este repositorio contiene el desarrollo del front web | [LINK](https://github.com/MISO-4501-2024-G8/sa-front-web) | [URL](https://d1jiuccttec78g.cloudfront.net)|
|3|sa-ms-js-registerlogin | Back | Microservicio desarrollado en javascript para el registro, login, y manejo de la sesion del usuario | [LINK](https://github.com/MISO-4501-2024-G8/sa-ms-js-registerlogin)|[URL](https://lb-ms-js-registerlogin-725391049.us-east-1.elb.amazonaws.com)|
|4|sa-ms-js-third-mngr| Back | Microservicio desarrollado en javascript para el manejo de Servicios de Terceros | [LINK](https://github.com/MISO-4501-2024-G8/sa-ms-js-third-mngr)|[URL](http://lb-ms-js-third-mngr-953349898.us-east-1.elb.amazonaws.com/)|
|5|sa-ms-py-calendar-mngr| Back | Micro servicio desarrollado en python para el manejo de fechas y funcionamiento del calendario | [LINK](https://github.com/MISO-4501-2024-G8/sa-ms-py-calendar-mngr) | [URL](https://lb-ms-py-calendar-mngr-1269308635.us-east-1.elb.amazonaws.com) |
|6|sa-ms-js-plan-mngr| Back |Microservicio desarrollado en javascript para el manejo de planes| [LINK](https://github.com/MISO-4501-2024-G8/sa-ms-js-plan-mngr) | [URL](http://lb-ms-js-plan-mngr-887624549.us-east-1.elb.amazonaws.com/) |
|7|sa-ms-py-training-mngr| Back | Microservicio desarrollado en python para el manejo del Plan Entrenamiento, Rutina de Alimentación y Rutina de Descanso y Definición situación critica | [LINK](https://github.com/MISO-4501-2024-G8/sa-ms-py-training-mngr) | |
|8| sa-ms-py-event-mngr| Back | Microservicio desarrollado en python para el manejo de Eventos | [LINK](https://github.com/MISO-4501-2024-G8/sa-ms-py-event-mngr) |  |
|9| sa-ms-py-route-mngr | Back | Microservicio desarrollado en python para el manejo de Rutas | [LINK](https://github.com/MISO-4501-2024-G8/sa-ms-py-route-mngr) |  |
|10|sa-ms-py-session-mngr | Back | Microservicio desarrollado en python para el manejo de Sesion Deportiva, Registro de datos en tiempo real, Cumplimiento de Objetivos | [LINK](https://github.com/MISO-4501-2024-G8/sa-ms-py-session-mngr) |  |
|11|sa-ms-py-workout-mngr | Back | Microservicio desarrollado en Python para el manejo de Habitos Deportivos, Indicadores, Problemas Fisicos, Objetivos cumplidos, Indicadores de Salud | [LINK](https://github.com/MISO-4501-2024-G8/sa-ms-py-workout-mngr) |  |
|12|sa-ms-js-trainer-mngr| Back | Microservicio desarrollado en javascript para el manejo del Manager de Entrenador y Deportologo | [LINK](https://github.com/MISO-4501-2024-G8/sa-ms-js-trainer-mngr) |  |


