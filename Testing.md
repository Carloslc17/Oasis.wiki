<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Testing</h1>
<h2>Estrategia de Pruebas</h2>
<p>El proyecto <strong>Oasis</strong> incluye una suite de pruebas automatizadas ejecutadas con <strong>Maven</strong> y el framework de testing integrado en Spring Boot.</p>
<hr>
<h2>Ejecución de los Tests</h2>
<p>Para ejecutar todas las pruebas del proyecto:</p>
<pre><code class="language-bash">mvn test
</code></pre>
<p>Los resultados se generan en el directorio:</p>
<pre><code>target/surefire-reports/
</code></pre>
<hr>
<h2>Estructura de los Tests</h2>
<p>Los tests se encuentran en:</p>
<pre><code>src/test/java/es/uclm/OasisProject/
</code></pre>
<p>Esta estructura refleja la del código principal, facilitando la localización de las pruebas asociadas a cada componente.</p>
<hr>
<h2>Tipos de Pruebas</h2>
<h3>Pruebas Unitarias</h3>
<p>Verifican el comportamiento aislado de componentes individuales (entidades, lógica de negocio) sin depender de otros módulos ni de la base de datos.</p>
<h3>Pruebas de Integración</h3>
<p>Comprueban la interacción entre capas de la aplicación (controladores, servicios, repositorios) y la correcta comunicación con la base de datos Apache Derby embebida.</p>
<h3>Pruebas de Contexto Spring</h3>
<p>Verifican que el contexto de Spring Boot carga correctamente y que todos los beans se inicializan sin errores.</p>
<hr>
<h2>Tecnologías de Testing</h2>

Herramienta | Uso
-- | --
JUnit 5 | Framework principal de pruebas unitarias
Spring Boot Test | Utilidades para pruebas de integración con contexto Spring
Spring Security Test | Pruebas de endpoints con autenticación simulada
Maven Surefire Plugin | Ejecución y reporte de los tests en el build

<h1>Diseño de pruebas</h1>
<h2>1. GestorUsuarios</h2>
<h3>Clases de equivalencia</h3>
<h3>Valores límite</h3>
<h3>Conjetura de errores</h3>
<h2>2. GestorInmuebles</h2>
<h3>Clases de equivalencia</h3>
<h3>Valores límite</h3>
<h3>Conjetura de errores</h3>
<h2>3. GestorBusquedas</h2>
<h3>Clases de equivalencia</h3>
<h3>Valores límite</h3>
<h3>Conjetura de errores</h3>
<h2>4. GestorReservas</h2>
<h3>Clases de equivalencia</h3>
<h3>Valores límite</h3>
<h3>Conjetura de errores</h3>
<h2>5. GestorNotificaciones</h2>
<h3>Clases de equivalencia</h3>
<h3>Valores límite</h3>
<h3>Conjetura de errores</h3>
<h2>6. GestorPagos</h2>
<h3>Clases de equivalencia</h3>
<h3>Valores límite</h3>
<h3>Conjetura de errores</h3>

</body></html><!--EndFragment-->
</body>
</html>