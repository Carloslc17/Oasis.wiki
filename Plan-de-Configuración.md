# Plan de Configuración — Proyecto Oasis

*Ingeniería del Software II · Universidad de Castilla-La Mancha*

**Integrantes:** Mario Castro Hernández, Javier Calvo Díez, Alberto Corroto Fernández, Álvaro Rayo Gallego

---

## Índice

1. Introducción
2. Criterios para Identificación de Elementos de Configuración
3. Responsabilidades y Autoridades
4. Organización del Proyecto
5. Responsabilidades de la GC
6. Políticas Aplicables, Directivas y Procedimientos
7. Actividades Planificadas, Agenda y Recursos
8. Mantenimiento del Plan de GC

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
| **Git + GitHub** | Control de versiones y gestión de ramas |
| **Maven** | Gestión de dependencias y ciclo de build |
| **Spring Boot 3.3.2** | Framework principal de la aplicación web |
| **Thymeleaf** | Motor de plantillas para las vistas web |
| **Apache Derby** | Base de datos embebida |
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
| Plantillas de vistas | `src/main/resources/templates/` | Páginas Thymeleaf |
| Recursos estáticos | `src/main/resources/static/` | Hojas de estilo CSS e imágenes |
| Configuración de la app | `src/main/resources/application.properties` | Datasource Derby, JPA, Spring |
| Configuración de build | `pom.xml` | Dependencias Maven, plugins |
| Código de pruebas | `src/test/java/` | Tests unitarios de todas las capas |
| Configuración Maven | `.mvn/jvm.config`, `.mvn/maven.config` | Opciones de JVM y parámetros de Maven |
| Documentación | Wiki del repositorio | Plan de GC, manuales, diagramas |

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

Responsable de garantizar que el código producido cumple los principios básicos de desarrollo software: **LoB**, **DRY**, **SoC** y derivados. También se encarga de evitar código muerto, variables no usadas y variables globales innecesarias, apoyándose en los informes de **SonarQube**.

**Responsable:** Mario Castro Hernández

### Testing y Pruebas

Responsable de diseñar y ejecutar los tests necesarios para verificar el correcto funcionamiento de las distintas capas del sistema. Los errores detectados se almacenan en los logs de JaCoCo/Surefire para que el equipo de desarrollo pueda corregirlos.

**Responsables:** Javier Calvo Díez, Álvaro Rayo Gallego

---

## 4. Organización del Proyecto

El proyecto sigue una **metodología ágil Scrum**, con entregas incrementales organizadas en sprints. La estrategia de ramificación en Git es la siguiente:

| Rama | Propósito |
|---|---|
| `master` | Última versión estable, etiquetada con `vX.Y.Z` |
| `release` | Pre-producción, paso previo antes de fusionar en `master` |
| `development` | Implementaciones activas y en pruebas |
| `feature/*` | Desarrollo de nuevas funcionalidades |
| `hotfix/*` | Resolución de errores críticos en producción |
| `mantenimiento` | Corrección de issues de Sonar y mejora de mantenibilidad |

---

## 5. Responsabilidades de la GC

- Identificar y controlar todos los elementos de configuración listados en la sección 2.
- Establecer líneas base al final de cada sprint y en cada entrega al Product Owner.
- Documentar todos los cambios mediante commits descriptivos y RFCs en el sistema de seguimiento de tareas.
- Mantener actualizada la wiki del repositorio como repositorio central de documentación.
- Realizar auditorías de configuración periódicas por sprint.
- Supervisar la cobertura de tests con JaCoCo y la calidad del código con SonarQube antes de cada fusión a `master`.

---

## 6. Políticas Aplicables, Directivas y Procedimientos

### Políticas de Control de Cambios

Todos los cambios significativos deben pasar por revisión del CCB. Las **solicitudes de cambio (RFC)** deben documentarse en el sistema de seguimiento de tareas y evaluarse por su impacto antes de ser aprobadas. Ningún cambio se fusiona directamente en `master` o `development` sin pasar por Pull Request.

### Directivas de Versionado

El proyecto utiliza versionado semántico `vX.Y.Z`. Cada nuevo tag en `master` debe incluir número de versión justificado, descripción de los cambios (changelog) y confirmación de que los tests pasan y SonarQube no reporta nuevos issues críticos.

### Procedimientos

**1. Solicitud de Cambio (RFC):** Se crea una tarea en Kanban con descripción, motivación, impacto estimado y rama destino.

**2. Revisión de Cambios:** El CCB revisa el RFC en la reunión de sprint o vía comentarios en el Pull Request. Se aprueba o rechaza con justificación documentada.

**3. Implementación del Cambio:** El desarrollador crea la rama correspondiente, implementa el cambio y abre un Pull Request hacia la rama destino.

**4. Verificación y Aprobación:** Se ejecuta `mvn test`, se revisa SonarQube y, una vez aprobado por al menos otro miembro del equipo, se fusiona y elimina la rama auxiliar.

---

## 7. Actividades Planificadas, Agenda y Recursos

### Agendas de la GC

**Revisiones de Cambio (semanal):** Reunión de sprint para revisar ramas activas, RFCs pendientes y posibles conflictos de integración.

**Control de Versiones (fin de sprint):** Se ejecutan todos los tests, se genera el informe de cobertura con JaCoCo y se revisa el dashboard de SonarQube antes de la release.

**Liberaciones y Entregas (cada sprint):** Se crea la rama `release/vX.Y.Z`, se realizan pruebas finales y se fusiona en `master` con el tag correspondiente.

### Recursos

| Recurso | Herramienta |
|---|---|
| Repositorio y ramas | GitHub |
| Build y dependencias | Maven 3 + Spring Boot 3.3.2 |
| Base de datos | Apache Derby |
| Cobertura de tests | JaCoCo |
| Calidad de código | SonarQube |
| Seguimiento de tareas | Kanban |

---

## 8. Mantenimiento del Plan de GC

El Plan de Gestión de Configuración se revisará al comienzo de cada fase crítica del proyecto y cuando se produzcan cambios significativos en la arquitectura, las herramientas o los miembros del equipo. Las revisiones se documentarán en el historial de la wiki y se notificarán a todos los miembros del equipo.

---

*Última actualización: junio 2026*