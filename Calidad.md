<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Calidad</h1>
<h2>Criterios de Calidad</h2>
<p>El proyecto <strong>Oasis</strong> aplica una serie de criterios y prácticas para garantizar la calidad del código y del producto entregado.</p>
<h2>Análisis de código</h2>
<p>La principal herramienta utilizada para evaluar la calidad del proyecto es SonarQube/SonarCloud, integrada en el proceso de desarrollo para analizar automáticamente el código fuente.

El análisis realizado permite detectar:
- Bugs: posibles errores de implementación que podrían provocar comportamientos incorrectos.
- Vulnerabilities: problemas de seguridad potenciales detectados mediante análisis estático.
- Code Smells: malas prácticas de programación o fragmentos de código que dificultan el mantenimiento.
- Duplicaciones: bloques de código repetidos que aumentan la complejidad y el coste de mantenimiento.
- Cobertura de tests: porcentaje de código validado mediante pruebas automatizadas.
- Maintainability Rating: evaluación de la facilidad de mantenimiento del proyecto.
- Reliability Rating: medida de la fiabilidad del código respecto a errores potenciales.
- Security Rating: evaluación de riesgos de seguridad detectados.
</p>

<h2>Resultados</h2>

Tipo error | Cantidad | Final
-- | -- | --
Consistencia | 68 | 68
Intencionalidad | 21 | 21
Adaptabilidad | 20 | 20
Responsabilidad | 0 | 0

<p> Parte de estos issues de SonarQube, los mas críticos, se corregiran durante el Sprint de Calidad y Testing antes de pasar a pre-producción. 
    Una vez lanzado el sistema, durante la fase de mantenimiento planificada en: <a href="https://github.com/Carloslc17/Oasis/wiki/Plan-de-Mantenimiento"> Plan de mantenimiento</a> , se seguiran revisando y corrigiendo el resto. </p>

<h2>Objetivos de calidad</h2>

El proyecto establece como objetivos:

- Mantener una valoración alta de mantenibilidad.
- Minimizar la aparición de bugs y vulnerabilidades.
- Reducir duplicaciones de código.
- Garantizar cobertura suficiente mediante testing automatizado.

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
<li>Consulta la sección de <a href="https://github.com/Carloslc17/Oasis/wiki/Testing">Testing</a> para más detalle.</li>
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
</html>