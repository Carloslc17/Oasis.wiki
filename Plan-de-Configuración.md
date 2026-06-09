<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Plan de Configuración — Proyecto Oasis</h1>
<p><em>Ingeniería del Software II · Universidad de Castilla-La Mancha</em></p>
<p><strong>Integrantes:</strong> Mario Castro Hernández, Javier Calvo Díez, Alberto Corroto Fernández, Álvaro Rayo Gallego</p>
<hr>
<h2>Índice</h2>
<ol>
<li><a href="https://claude.ai/chat/cbd1c94e-9540-4865-b1a4-e7ad266c1680#1-introducci%C3%B3n">Introducción</a></li>
<li><a href="https://claude.ai/chat/cbd1c94e-9540-4865-b1a4-e7ad266c1680#2-criterios-para-identificaci%C3%B3n-de-elementos-de-configuraci%C3%B3n">Criterios para Identificación de Elementos de Configuración</a></li>
<li><a href="https://claude.ai/chat/cbd1c94e-9540-4865-b1a4-e7ad266c1680#3-responsabilidades-y-autoridades">Responsabilidades y Autoridades</a></li>
<li><a href="https://claude.ai/chat/cbd1c94e-9540-4865-b1a4-e7ad266c1680#4-organizaci%C3%B3n-del-proyecto">Organización del Proyecto</a></li>
<li><a href="https://claude.ai/chat/cbd1c94e-9540-4865-b1a4-e7ad266c1680#5-responsabilidades-de-la-gc">Responsabilidades de la GC</a></li>
<li><a href="https://claude.ai/chat/cbd1c94e-9540-4865-b1a4-e7ad266c1680#6-pol%C3%ADticas-aplicables-directivas-y-procedimientos">Políticas Aplicables, Directivas y Procedimientos</a></li>
<li><a href="https://claude.ai/chat/cbd1c94e-9540-4865-b1a4-e7ad266c1680#7-actividades-planificadas-agenda-y-recursos">Actividades Planificadas, Agenda y Recursos</a></li>
<li><a href="https://claude.ai/chat/cbd1c94e-9540-4865-b1a4-e7ad266c1680#8-mantenimiento-del-plan-de-gc">Mantenimiento del Plan de GC</a></li>
</ol>
<hr>
<h2>1. Introducción</h2>
<h3>Propósito del Plan</h3>
<p>El propósito de este plan es definir y estructurar las actividades de gestión de configuración (GC) para garantizar la integridad, la trazabilidad y el control de los elementos de configuración del proyecto <strong>Oasis</strong>, una plataforma web de gestión de alquiler de inmuebles. El plan abarca desde el desarrollo hasta la entrega y mantenimiento del sistema en producción.</p>
<h3>Alcance del Plan</h3>
<p>Este plan cubre todos los elementos de configuración del sistema Oasis, incluyendo: el código fuente Java, las plantillas Thymeleaf, las hojas de estilo CSS, los archivos de configuración de Spring Boot y Maven, los scripts de base de datos, los datos de prueba y cualquier otro componente que requiera control de versiones y trazabilidad a lo largo del ciclo de vida del proyecto.</p>
<h3>Relación con la Organización y Otros Proyectos</h3>
<p>Este plan se alinea con los estándares de configuración de la organización y coordina con las demás prácticas de IS II para asegurar consistencia en las prácticas de GC.</p>
<p>Las herramientas y sistemas con los que interactúa el proyecto son:</p>

Herramienta | Rol en el proyecto
-- | --
Git + GitHub | Control de versiones y gestión de ramas (Carloslc17/Oasis)
Maven | Gestión de dependencias y ciclo de build (pom.xml)
Spring Boot 3.3.2 | Framework principal de la aplicación web
Thymeleaf | Motor de plantillas para las vistas web
Apache Derby | Base de datos embebida (jdbc:derby:database)
Spring Data JPA | Capa de persistencia y acceso a datos
Spring Security | Autenticación y autorización de usuarios
SonarQube | Análisis estático de calidad del código
JaCoCo | Cobertura de código en las pruebas
JUnit 5 (Jupiter) | Framework de pruebas unitarias
Kanban | Gestión de tareas y funcionalidades pendientes


<hr>
<h2>8. Mantenimiento del Plan de GC</h2>
<p>El Plan de Gestión de Configuración se revisará:</p>
<ul>
<li>Al comienzo de cada fase crítica del proyecto (inicio de sprint, entrega al Product Owner).</li>
<li>Cuando se produzcan cambios significativos en la arquitectura, las herramientas o los miembros del equipo.</li>
</ul>
<p>Las revisiones del plan se documentarán con fecha y descripción del cambio en el historial de la wiki de GitHub. Todos los miembros del equipo recibirán notificación del cambio a través del repositorio.</p>
<hr>
<p><em>Última actualización: junio 2026</em></p></body></html><!--EndFragment-->
</body>
</html># Plan de Configuración — Proyecto Oasis

*Ingeniería del Software II · Universidad de Castilla-La Mancha*

**Integrantes:** Mario Castro Hernández, Javier Calvo Díez, Alberto Corroto Fernández, Álvaro Rayo Gallego

---

## Índice

1. [[Introducción](https://claude.ai/chat/cbd1c94e-9540-4865-b1a4-e7ad266c1680#1-introducci%C3%B3n)](#1-introducción)
2. [[Criterios para Identificación de Elementos de Configuración](https://claude.ai/chat/cbd1c94e-9540-4865-b1a4-e7ad266c1680#2-criterios-para-identificaci%C3%B3n-de-elementos-de-configuraci%C3%B3n)](#2-criterios-para-identificación-de-elementos-de-configuración)
3. [[Responsabilidades y Autoridades](https://claude.ai/chat/cbd1c94e-9540-4865-b1a4-e7ad266c1680#3-responsabilidades-y-autoridades)](#3-responsabilidades-y-autoridades)
4. [[Organización del Proyecto](https://claude.ai/chat/cbd1c94e-9540-4865-b1a4-e7ad266c1680#4-organizaci%C3%B3n-del-proyecto)](#4-organización-del-proyecto)
5. [[Responsabilidades de la GC](https://claude.ai/chat/cbd1c94e-9540-4865-b1a4-e7ad266c1680#5-responsabilidades-de-la-gc)](#5-responsabilidades-de-la-gc)
6. [[Políticas Aplicables, Directivas y Procedimientos](https://claude.ai/chat/cbd1c94e-9540-4865-b1a4-e7ad266c1680#6-pol%C3%ADticas-aplicables-directivas-y-procedimientos)](#6-políticas-aplicables-directivas-y-procedimientos)
7. [[Actividades Planificadas, Agenda y Recursos](https://claude.ai/chat/cbd1c94e-9540-4865-b1a4-e7ad266c1680#7-actividades-planificadas-agenda-y-recursos)](#7-actividades-planificadas-agenda-y-recursos)
8. [[Mantenimiento del Plan de GC](https://claude.ai/chat/cbd1c94e-9540-4865-b1a4-e7ad266c1680#8-mantenimiento-del-plan-de-gc)](#8-mantenimiento-del-plan-de-gc)

---

## 1. Introducción

### Propósito del Plan

El propósito de este plan es definir y estructurar las actividades de gestión de configuración (GC) para garantizar la integridad, la trazabilidad y el control de los elementos de configuración del proyecto **Oasis**, una plataforma web de gestión de alquiler de inmuebles. El plan abarca desde el desarrollo hasta la entrega y mantenimiento del sistema en producción.

### Alcance del Plan

Este plan cubre todos los elementos de configuración del sistema Oasis, incluyendo: el código fuente Java, las plantillas Thymeleaf, las hojas de estilo CSS, los archivos de configuración de Spring Boot y Maven, los scripts de base de datos, los datos de prueba y cualquier otro componente que requiera control de versiones y trazabilidad a lo largo del ciclo de vida del proyecto.

### Relación con la Organización y Otros Proyectos

Este plan se alinea con los estándares de configuración de la organización y coordina con las demás prácticas de IS II para asegurar consistencia en las prácticas de GC.

Las herramientas y sistemas con los que interactúa el proyecto son:

| Herramienta | Rol en el proyecto |
|---|---|
| **Git + GitHub** | Control de versiones y gestión de ramas (`Carloslc17/Oasis`) |
| **Maven** | Gestión de dependencias y ciclo de build (`pom.xml`) |
| **Spring Boot 3.3.2** | Framework principal de la aplicación web |
| **Thymeleaf** | Motor de plantillas para las vistas web |
| **Apache Derby** | Base de datos embebida (`jdbc:derby:database`) |
| **Spring Data JPA** | Capa de persistencia y acceso a datos |
| **Spring Security** | Autenticación y autorización de usuarios |
| **SonarQube** | Análisis estático de calidad del código |
| **JaCoCo** | Cobertura de código en las pruebas |
| **JUnit 5 (Jupiter)** | Framework de pruebas unitarias |
| **Kanban** | Gestión de tareas y funcionalidades pendientes |

### Términos Claves

- **Elemento de Configuración (EC):** Cualquier producto, componente software o artefacto controlado por la GC.
- **Línea Base (Baseline):** Versión establecida y aprobada de un conjunto de elementos de configuración, usada como referencia para un sprint o entrega.
- **Gestión de Cambios:** Control formal sobre las modificaciones realizadas en los elementos de configuración.
- **RFC (Request for Change):** Solicitud formal de cambio sobre uno o más elementos de configuración.
- **CCB (Change Control Board):** Órgano responsable de revisar y aprobar las solicitudes de cambio.

### Referencias

- Estándares internos de la organización en gestión de configuración.
- **IEEE 828** para la documentación de configuración de software.
- **ISO 12207** para procesos de ciclo de vida del software.

---

## 2. Criterios para Identificación de Elementos de Configuración

Los elementos de configuración del proyecto Oasis se identifican y organizan de la siguiente forma:

| Categoría | Ubicación | Descripción |
|---|---|---|
| Código fuente Java | `src/main/java/` | Controladores de dominio, entidades, persistencia y presentación |
| Plantillas de vistas | `src/main/resources/templates/` | Páginas Thymeleaf (Busquedas, FormularioInmueble, HomePropietario, etc.) |
| Recursos estáticos | `src/main/resources/static/` | Hojas de estilo CSS e imágenes |
| Configuración de la app | `src/main/resources/application.properties` | Datasource Derby, JPA, Spring |
| Configuración de build | `pom.xml` | Dependencias Maven, plugins (Surefire, JaCoCo, Sonar) |
| Código de pruebas | `src/test/java/` | Tests unitarios de controladores, entidades, persistencia y presentación |
| Configuración Maven | `.mvn/jvm.config`, `.mvn/maven.config` | Opciones de JVM y parámetros de Maven |
| Documentación | `doc/` (wiki) | Plan de GC, manuales, diagramas |

**Esquema de versionado semántico:** `vX.Y.Z`
- **X** — Versión mayor (cambio arquitectónico o funcional importante)
- **Y** — Versión menor (nueva funcionalidad añadida)
- **Z** — Parche o corrección de errores

---

## 3. Responsabilidades y Autoridades

> **CEO / Responsable Principal del Proyecto: Mario Castro Hernández**

### Control de Configuración

El CCB está formado por el equipo de desarrollo al completo. Todo cambio crítico en la configuración debe ser acordado por consenso del equipo antes de aprobarse y aplicarse. El responsable final de la aprobación es **Mario Castro Hernández**.

### Equipo de Desarrollo

Responsable de implementar y documentar los cambios, garantizar la integridad de los elementos de configuración a través del uso de ramas en Git, y asegurar que cada cambio se realiza en la rama correspondiente y queda debidamente registrado.

| Miembro | Área principal |
|---|---|
| Mario Castro Hernández | CEO, Control de Configuración, Control de Calidad |
| Javier Calvo Díez | Desarrollo, Testing y Pruebas |
| Alberto Corroto Fernández | Desarrollo |
| Álvaro Rayo Gallego | Desarrollo, Testing y Pruebas |

### Control de Calidad

Responsable de garantizar que el código producido cumple los principios básicos de desarrollo software: **LoB** (Law of Demeter), **DRY** (Don't Repeat Yourself), **SoC** (Separation of Concerns) y derivados. También se encarga de evitar código muerto, variables no usadas, variables globales innecesarias, etc., apoyándose en los informes de **SonarQube**.

**Responsable:** Mario Castro Hernández

### Testing y Pruebas

Responsable de diseñar y ejecutar los tests necesarios (`mvn test`) para verificar el correcto funcionamiento de las distintas capas del sistema (controladores, entidades, persistencia y presentación). Los errores detectados se almacenan en los logs de JaCoCo/Surefire para que el equipo de desarrollo pueda corregirlos.

**Responsables:** Javier Calvo Díez, Álvaro Rayo Gallego

---

## 4. Organización del Proyecto

El proyecto sigue una **metodología ágil Scrum**, con entregas incrementales organizadas en sprints. La gestión de configuración se integra en el ciclo de desarrollo ágil, asegurando que cada incremento se entrega con una línea base aprobada y libre de errores críticos.

La estrategia de ramificación en Git es la siguiente:

```
master
  └── release       (pre-producción antes de cada versión estable)
       └── development   (integraciones activas en prueba)
            ├── feature/nombre-funcionalidad   (nuevas funcionalidades)
            ├── hotfix/descripcion-error       (correcciones urgentes en producción)
            └── mantenimiento                  (mejoras de mantenibilidad — issues Sonar)
```

| Rama | Propósito |
|---|---|
| `master` | Última versión estable. Versión etiquetada con `vX.Y.Z` |
| `release` | Pre-producción. Paso previo antes de fusionar en `master` |
| `development` | Implementaciones activas y en pruebas |
| `feature/*` | Desarrollo de nuevas funcionalidades |
| `hotfix/*` | Resolución de errores críticos detectados en producción |
| `mantenimiento` | Corrección de issues de Sonar y mejora de mantenibilidad |

---

## 5. Responsabilidades de la GC

Las responsabilidades de la GC en el proyecto Oasis son:

- Identificar y controlar todos los elementos de configuración listados en la sección 2.
- Establecer líneas base al final de cada sprint y en cada entrega al Product Owner.
- Documentar todos los cambios de configuración y su justificación mediante commits descriptivos y RFCs en el sistema de seguimiento de tareas.
- Mantener actualizada la wiki del repositorio (`Carloslc17/Oasis/wiki`) como repositorio central de documentación del proyecto.
- Realizar auditorías de configuración periódicas (por sprint) para verificar la alineación con los objetivos del proyecto.
- Supervisar la cobertura de tests mediante los informes de JaCoCo y la calidad del código mediante SonarQube antes de cada fusión a `master`.

---

## 6. Políticas Aplicables, Directivas y Procedimientos

### Políticas de Control de Cambios

Todos los cambios significativos en los elementos de configuración deben pasar por revisión del CCB (equipo completo). Las **solicitudes de cambio (RFC)** deben documentarse en el sistema de seguimiento de tareas (Kanban/Jira) y evaluarse por su impacto antes de ser aprobadas.

Ningún cambio se fusiona directamente en `master` o `development` sin haber pasado por la rama correspondiente (`feature/`, `hotfix/` o `mantenimiento`) y haber sido revisado mediante **Pull Request**.

### Directivas de Versionado

El proyecto utiliza versionado semántico `vX.Y.Z`. Cada nuevo tag en `master` debe incluir:

- Número de versión justificado.
- Descripción de los cambios incluidos (changelog).
- Confirmación de que los tests pasan (`mvn test`) y SonarQube no reporta nuevos issues críticos.

### Procedimientos

**1. Solicitud de Cambio (RFC)**
Los cambios se solicitan creando una tarea en el sistema de seguimiento (Kanban). La tarea debe incluir: descripción del cambio, motivación, impacto estimado y rama destino.

**2. Revisión de Cambios**
El CCB (equipo) revisa el RFC durante la reunión de sprint o de forma asíncrona vía comentarios en el Pull Request de GitHub. Se aprueba o rechaza con justificación documentada.

**3. Implementación del Cambio**
El desarrollador asignado crea la rama correspondiente desde `development` (o desde `master` en caso de `hotfix`), implementa el cambio y abre un Pull Request hacia la rama destino.

**4. Verificación y Aprobación**
Antes de fusionar, se ejecuta `mvn test` para asegurar que todos los tests pasan y se revisa el informe de SonarQube. Una vez aprobado por al menos otro miembro del equipo, el cambio se fusiona y la rama auxiliar se elimina.

---

## 7. Actividades Planificadas, Agenda y Recursos

### Agendas de la GC

**Revisiones de Cambio (semanal — Sprint)**
Reunión semanal de sprint para revisar el estado de las ramas activas, las RFCs pendientes y los posibles conflictos de integración.

**Control de Versiones (al finalizar todas las funcionalidades de un sprint)**
Auditoría conjunta del sistema: se ejecutan todos los tests (`mvn test`), se genera el informe de cobertura con JaCoCo (`mvn site`) y se revisa el dashboard de SonarQube para verificar que no hay deuda técnica nueva antes de la release.

**Liberaciones y Entregas (cada sprint)**
Al cierre de cada sprint, se crea una rama `release/vX.Y.Z`, se realizan las pruebas finales de integración y, una vez validada, se fusiona en `master` con el tag correspondiente. La entrega se documenta en la wiki.

### Recursos

| Recurso | Herramienta |
|---|---|
| Repositorio y ramas | GitHub (`Carloslc17/Oasis`) |
| Build y dependencias | Maven 3 + Spring Boot 3.3.2 |
| Base de datos | Apache Derby (embebida) |
| Cobertura de tests | JaCoCo (`mvn site`) |
| Calidad de código | SonarQube (`mvn sonar:sonar`) |
| Seguimiento de tareas | Kanban |

---

## 8. Mantenimiento del Plan de GC

El Plan de Gestión de Configuración se revisará:

- Al comienzo de cada fase crítica del proyecto (inicio de sprint, entrega al Product Owner).
- Cuando se produzcan cambios significativos en la arquitectura, las herramientas o los miembros del equipo.

Las revisiones del plan se documentarán con fecha y descripción del cambio en el historial de la wiki de GitHub. Todos los miembros del equipo recibirán notificación del cambio a través del repositorio.

---

*Última actualización: junio 2026*