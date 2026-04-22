<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Plan de Mantenimiento</h1>
<h2>Objetivo</h2>
<p>El plan de mantenimiento define las acciones necesarias para garantizar el correcto funcionamiento de la aplicación <strong>Oasis</strong> a lo largo de su ciclo de vida, así como para gestionar la incorporación de mejoras y la corrección de errores.</p>
<hr>
<h2>Tipos de Mantenimiento</h2>
<h3>1. Mantenimiento Correctivo</h3>
<p>Corrección de errores o fallos detectados en la aplicación durante su uso.</p>
<ul>
<li>Los bugs se registran como <strong>issues</strong> con la etiqueta <code>bug</code> en GitHub.</li>
<li>Se priorizan según su impacto en la funcionalidad del sistema.</li>
<li>Se asignan al sprint en curso para su resolución.</li>
</ul>
<p>Ejemplo: <a href="https://github.com/Carloslc17/Oasis/issues/8">#8 — Corregir fallo al cargar HTML</a>, detectado y resuelto en el Sprint 2.</p>
<h3>2. Mantenimiento Evolutivo</h3>
<p>Incorporación de nuevas funcionalidades o mejoras sobre las existentes.</p>
<ul>
<li>Las nuevas funcionalidades se registran como issues con la etiqueta <code>enhancement</code>.</li>
<li>Se planifican en los sprints correspondientes según prioridad.</li>
<li>Ejemplo: filtros avanzados y sistema de reservas, planificados en el Sprint 3.</li>
</ul>
<h3>3. Mantenimiento Adaptativo</h3>
<p>Adaptaciones necesarias ante cambios en el entorno tecnológico.</p>
<ul>
<li>Actualización de dependencias de Maven cuando se publiquen nuevas versiones.</li>
<li>Compatibilidad con nuevas versiones de Java (actualmente Java 21).</li>
<li>Actualización de Spring Boot si se detectan vulnerabilidades de seguridad.</li>
</ul>
<h3>4. Mantenimiento Preventivo</h3>
<p>Acciones proactivas para evitar problemas futuros.</p>
<ul>
<li>Revisión periódica de las dependencias del proyecto (<code>pom.xml</code>).</li>
<li>Ejecución regular de los tests con <code>mvn test</code> para detectar regresiones.</li>
<li>Revisión del código ante cambios significativos en la lógica de negocio.</li>
</ul>
<hr>
<h2>Procedimiento ante un Bug</h2>
<ol>
<li>Detectar y reproducir el error.</li>
<li>Abrir un <strong>issue</strong> en GitHub con la etiqueta <code>bug</code> y descripción del problema.</li>
<li>Asignarlo al sprint en curso.</li>
<li>Desarrollar la corrección en una rama específica.</li>
<li>Verificar que los tests siguen pasando tras la corrección.</li>
<li>Cerrar el issue una vez validada la solución.</li>
</ol>
<hr>
<h2>Dependencias Clave a Mantener</h2>

Dependencia | Versión actual | Notas
-- | -- | --
Java | 21 | LTS — versión estable recomendada
Spring Boot | Ver pom.xml | Revisar actualizaciones de seguridad
Apache Derby | Ver pom.xml | Base de datos embebida para desarrollo local
Thymeleaf | Ver pom.xml | Motor de plantillas frontend
Maven | - | Herramienta de build y gestión de dependencias

</body></html><!--EndFragment-->
</body>
</html># Plan de Mantenimiento

## Objetivo

El plan de mantenimiento define las acciones necesarias para garantizar el correcto funcionamiento de la aplicación **Oasis** a lo largo de su ciclo de vida, así como para gestionar la incorporación de mejoras y la corrección de errores.

---

## Tipos de Mantenimiento

### 1. Mantenimiento Correctivo
Corrección de errores o fallos detectados en la aplicación durante su uso.

- Los bugs se registran como **issues** con la etiqueta `bug` en GitHub.
- Se priorizan según su impacto en la funcionalidad del sistema.
- Se asignan al sprint en curso para su resolución.

Ejemplo: [[#8 — Corregir fallo al cargar HTML](https://github.com/Carloslc17/Oasis/issues/8)](https://github.com/Carloslc17/Oasis/issues/8), detectado y resuelto en el Sprint 2.

### 2. Mantenimiento Evolutivo
Incorporación de nuevas funcionalidades o mejoras sobre las existentes.

- Las nuevas funcionalidades se registran como issues con la etiqueta `enhancement`.
- Se planifican en los sprints correspondientes según prioridad.
- Ejemplo: filtros avanzados y sistema de reservas, planificados en el Sprint 3.

### 3. Mantenimiento Adaptativo
Adaptaciones necesarias ante cambios en el entorno tecnológico.

- Actualización de dependencias de Maven cuando se publiquen nuevas versiones.
- Compatibilidad con nuevas versiones de Java (actualmente Java 21).
- Actualización de Spring Boot si se detectan vulnerabilidades de seguridad.

### 4. Mantenimiento Preventivo
Acciones proactivas para evitar problemas futuros.

- Revisión periódica de las dependencias del proyecto (`pom.xml`).
- Ejecución regular de los tests con `mvn test` para detectar regresiones.
- Revisión del código ante cambios significativos en la lógica de negocio.

---

## Procedimiento ante un Bug

1. Detectar y reproducir el error.
2. Abrir un **issue** en GitHub con la etiqueta `bug` y descripción del problema.
3. Asignarlo al sprint en curso.
4. Desarrollar la corrección en una rama específica.
5. Verificar que los tests siguen pasando tras la corrección.
6. Cerrar el issue una vez validada la solución.

---

## Dependencias Clave a Mantener

| Dependencia | Versión actual | Notas |
|---|---|---|
| Java | 21 | LTS — versión estable recomendada |
| Spring Boot | Ver `pom.xml` | Revisar actualizaciones de seguridad |
| Apache Derby | Ver `pom.xml` | Base de datos embebida para desarrollo local |
| Thymeleaf | Ver `pom.xml` | Motor de plantillas frontend |
| Maven | - | Herramienta de build y gestión de dependencias |