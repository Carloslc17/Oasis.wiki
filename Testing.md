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
<ul>
  <li>Usuario existente.</li>
  <li>Usuario no existe.</li>
  <li>Login válido.</li>
  <li>Login duplicado.</li>
  <li>Contraseña válida.</li>
</ul>

<h3>Valores límite</h3>
<ul>
  <li>Login nulo.</li>
  <li>Login vacío ("").</li>
  <li>Contraseña vacía.</li>
  <li>Cadenas de texto muy largas.</li>
</ul>

<h3>Conjetura de errores</h3>
<ul>
  <li>No validar valores nulos puede provocar NullPointerException.</li>
  <li>No cifrar correctamente la contraseña.</li>
  <li>Permitir usuarios duplicados en la base de datos.</li>
  <li>Errores al distinguir entre tipos de usuario (propietario/inquilino).</li>
</ul>


<h2>2. GestorInmuebles</h2>

<h3>Clases de equivalencia</h3>
<ul>
  <li>Usuario no existe.</li>
  <li>Usuario no propietario.</li>
  <li>Propietario válido.</li>
  <li>Inmueble existente / inexistente.</li>
</ul>

<h3>Valores límite</h3>
<ul>
  <li>ID de inmueble negativo.</li>
  <li>ID de inmueble igual a 0.</li>
  <li>Objeto inmueble nulo.</li>
  <li>Disponibilidades sin datos.</li>
</ul>

<h3>Conjetura de errores</h3>
<ul>
  <li>Tipo de usuario incorrecto (propietario/inquilino).</li>
  <li>Asignar propietario incorrectamente al inmueble.</li>
  <li>Errores al acceder a listas de disponibilidades.</li>
  <li>Inserción de inmuebles incompletos.</li>
</ul>


<h2>3. GestorBusquedas</h2>

<h3>Clases de equivalencia</h3>
<ul>
  <li>Fechas válidas.</li>
  <li>Fechas inválidas (inicio > fin).</li>
  <li>Reserva directa.</li>
  <li>Política de cancelación válida o nula.</li>
  <li>Inmueble cumple filtros / no cumple.</li>
</ul>

<h3>Valores límite</h3>
<ul>
  <li>Fecha de inicio nula.</li>
  <li>Fecha de fin nula.</li>
  <li>Inicio igual a fin.</li>
  <li>Lista de inmuebles vacía.</li>
  <li>Disponibilidad sin fechas.</li>
</ul>

<h3>Conjetura de errores</h3>
<ul>
  <li>Comparación incorrecta de fechas.</li>
  <li>Disponibilidades nulas.</li>
  <li>Filtros mal aplicados.</li>
  <li>No controlar correctamente parámetros null.</li>
</ul>


<h2>4. GestorReservas</h2>

<h3>Clases de equivalencia</h3>
<ul>
  <li>Disponibilidad no existe.</li>
  <li>Usuario no inquilino.</li>
  <li>Usuario válido.</li>
  <li>Solicitud válida / inválida.</li>
  <li>Reserva directa verdadera o falsa.</li>
</ul>

<h3>Valores límite</h3>
<ul>
  <li>ID de disponibilidad negativo o cero.</li>
  <li>Login nulo o vacío.</li>
  <li>Disponibilidad sin fechas.</li>
  <li>Lista de reservas vacía.</li>
</ul>

<h3>Conjetura de errores</h3>
<ul>
  <li>No validar disponibilidad existente.</li>
  <li>Tipo de usuario incorrecto (propietario/inquilino).</li>
  <li>Creación incompleta de reservas.</li>
  <li>NullPointerException al acceder a propiedades.</li>
</ul>


<h2>5. GestorNotificaciones</h2>

<h3>Clases de equivalencia</h3>
<ul>
  <li>Usuario no existe.</li>
  <li>Usuario no propietario.</li>
  <li>Propietario válido.</li>
  <li>Solicitud existente / inexistente.</li>
</ul>

<h3>Valores límite</h3>
<ul>
  <li>Login nulo.</li>
  <li>ID de solicitud negativo.</li>
  <li>Lista de solicitudes vacía.</li>
  <li>Resultados nulos en DAO.</li>
</ul>

<h3>Conjetura de errores</h3>
<ul>
  <li>Tipo de usuario incorrecto (propietario/inquilino).</li>
  <li>Devolver null en lugar de lista vacía.</li>
  <li>Errores al acceder a datos inexistentes.</li>
  <li>Falta de validación en identificadores.</li>
</ul>


<h2>6. GestorPagos</h2>

<h3>Clases de equivalencia</h3>
<ul>
  <li>Disponibilidad no existe.</li>
  <li>Usuario no existe.</li>
  <li>Usuario no inquilino.</li>
  <li>Pago válido.</li>
</ul>

<h3>Valores límite</h3>
<ul>
  <li>ID de disponibilidad inválido.</li>
  <li>Método de pago nulo.</li>
  <li>Login nulo o vacío.</li>
  <li>Reserva no generada.</li>
</ul>

<h3>Conjetura de errores</h3>
<ul>
  <li>No validar disponibilidad correctamente.</li>
  <li>Errores al crear la reserva tras el pago.</li>
  <li>No insertar correctamente el pago.</li>
  <li>Problemas con el tipo de usuario.</li>
</ul>

<h2>7. Entidad Reserva</h2>

<h3>Clases de equivalencia</h3>
<ul>
  <li>Reserva sin pago asociado → isPagado devuelve false.</li>
  <li>Reserva con pago asociado → isPagado devuelve true.</li>
  <li>Fecha actual dentro del intervalo [fechaInicio, fechaFin] → isActiva devuelve true.</li>
  <li>Fecha actual anterior a fechaInicio → isActiva devuelve false.</li>
  <li>Fecha actual posterior a fechaFin → isActiva devuelve false.</li>
  <li>Comparaciones en extremos del intervalo → fechas iguales a inicio o fin son válidas.</li>
</ul>

<h3>Valores límite</h3>
<ul>
  <li>fechaInicio = fecha actual.</li>
  <li>fechaFin = fecha actual.</li>
  <li>fechaInicio = fechaFin.</li>
  <li>Fecha actual = inicio/fin del intervalo.</li>
  <li>Objeto pago nulo.</li>
</ul>

<h3>Conjetura de errores</h3>
<ul>
  <li>NullPointerException al no controlar valores nulos.</li>
  <li>Errores en la comparación de fechas pueden provocar resultados incorrectos en isActiva.</li>
  <li>isPagado puede fallar si el pago no se asigna correctamente</li>
  <li>Problemas en los límites del intervalo (inicio/fin) podrían provocar errores si no se consideran correctamente.</li>
</ul>


</body></html><!--EndFragment-->
</body>
</html>