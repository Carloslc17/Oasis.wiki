<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Calidad</h1>
<h2>Criterios de Calidad</h2>
<p>El proyecto <strong>Oasis</strong> aplica una serie de criterios y prácticas para garantizar la calidad del código y del producto entregado.</p>
<hr>
<h2>Arquitectura en Capas</h2>
<p>La aplicación sigue una <strong>arquitectura en capas</strong> que favorece la separación de responsabilidades y facilita el mantenimiento:</p>

Capa | Paquete | Responsabilidad
-- | -- | --
Presentación | presentation | Controladores web y vistas Thymeleaf
Dominio | domain/controllers y domain/entities | Lógica de negocio y entidades del modelo
Persistencia | persistence | Repositorios y acceso a datos con Spring Data JPA


<p>Esta separación asegura que cada capa tenga una única responsabilidad, siguiendo el principio de <strong>Single Responsibility</strong>.</p>
<hr>
<h2>Calidad de Seguridad</h2>
<ul>
<li>Autenticación y autorización gestionadas con <strong>Spring Security</strong>.</li>
<li>Acceso a recursos protegido por roles (<code>propietario</code> / <code>inquilino</code>).</li>
<li>Gestión segura de credenciales de usuario.</li>
</ul>
<hr>
<h2>Calidad del Testing</h2>
<ul>
<li>Suite de pruebas automatizadas ejecutada con cada build mediante <code>mvn test</code>.</li>
<li>Pruebas unitarias y de integración para los componentes principales.</li>
<li>Consulta la sección de <a href="https://claude.ai/chat/Testing">Testing</a> para más detalle.</li>
</ul>
<hr>
<h2>Gestión de Incidencias</h2>
<ul>
<li>Los <strong>bugs</strong> detectados se registran como issues con la etiqueta <code>bug</code> en GitHub.</li>
<li>Ejemplo: issue <a href="https://github.com/Carloslc17/Oasis/issues/8">#8</a> — <em>Corregir fallo al cargar HTML</em>, detectado y resuelto durante el Sprint 2.</li>
<li>Todos los bugs registrados han sido resueltos antes del cierre de su sprint correspondiente.</li>
</ul>
<hr>
<h2>Revisión de Código</h2>
<ul>
<li>El desarrollo se gestiona a través de <strong>commits</strong> en GitHub.</li>
<li>Los issues se cierran únicamente cuando la funcionalidad está completa y verificada.</li>
<li>El historial de cambios queda registrado en el repositorio para su trazabilidad.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Calidad

## Criterios de Calidad

El proyecto **Oasis** aplica una serie de criterios y prácticas para garantizar la calidad del código y del producto entregado.

---

## Arquitectura en Capas

La aplicación sigue una **arquitectura en capas** que favorece la separación de responsabilidades y facilita el mantenimiento:

| Capa | Paquete | Responsabilidad |
|---|---|---|
| **Presentación** | `presentation` | Controladores web y vistas Thymeleaf |
| **Dominio** | `domain/controllers` y `domain/entities` | Lógica de negocio y entidades del modelo |
| **Persistencia** | `persistence` | Repositorios y acceso a datos con Spring Data JPA |

Esta separación asegura que cada capa tenga una única responsabilidad, siguiendo el principio de **Single Responsibility**.

---

## Calidad de Seguridad

- Autenticación y autorización gestionadas con **Spring Security**.
- Acceso a recursos protegido por roles (`propietario` / `inquilino`).
- Gestión segura de credenciales de usuario.

---

## Calidad del [Testing](https://claude.ai/chat/Testing)

- Suite de pruebas automatizadas ejecutada con cada build mediante `mvn test`.
- Pruebas unitarias y de integración para los componentes principales.
- Consulta la sección de [Testing](Testing) para más detalle.

---

## Gestión de Incidencias

- Los **bugs** detectados se registran como issues con la etiqueta `bug` en GitHub.
- Ejemplo: issue [[#8](https://github.com/Carloslc17/Oasis/issues/8)](https://github.com/Carloslc17/Oasis/issues/8) — *Corregir fallo al cargar HTML*, detectado y resuelto durante el Sprint 2.
- Todos los bugs registrados han sido resueltos antes del cierre de su sprint correspondiente.

---

## Revisión de Código

- El desarrollo se gestiona a través de **commits** en GitHub.
- Los issues se cierran únicamente cuando la funcionalidad está completa y verificada.
- El historial de cambios queda registrado en el repositorio para su trazabilidad.