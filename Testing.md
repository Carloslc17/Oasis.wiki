<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Testing</h1>
<h2>Estrategia de Pruebas</h2>
<p>Para garantizar la calidad del software desarrollado, se ha aplicado una estrategia de testing basada en pruebas unitarias sobre las capas principales del sistema. Estas pruebas se han centrado especialmente en la lógica de negocio, donde se concentra la mayor complejidad y probabilidad de error.</p>

<h2>Herramientas utilizadas</h2>


<ul>
  <li><b>JUnit 5:</b> Framework utilizado para la creación y ejecución de pruebas unitarias.</li>
  <li><b>Mockito:</b> Herramienta empleada para simular dependencias, permitiendo aislar las clases bajo prueba.</li>
  <li><b>Maven Surefire Plugin:</b> Encargado de ejecutar automáticamente los tests durante el ciclo de vida del proyecto.</li>
  <li><b>JaCoCo:</b> Herramienta utilizada para medir la cobertura del código, identificando qué partes del sistema han sido testadas.</li>
  <li><b>SonarQube:</b> Plataforma de análisis de calidad de código, utilizada para evaluar cobertura, detectar errores y mejorar la mantenibilidad.</li>
</ul>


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


<h2>Herramientas de cobertura y ejecución</h2>

<h3>Maven Surefire Plugin</h3>
<p>
El plugin Maven Surefire se encarga de la ejecución automática de las pruebas unitarias durante el ciclo de vida del proyecto. 
Permite ejecutar todos los tests definidos en el directorio <code>src/test/java</code> y generar informes detallados sobre el estado de las pruebas.
</p>

<p>
Los resultados de la ejecución se almacenan en:
</p>
<pre><code>target/surefire-reports/</code></pre>

---

<h3>JaCoCo</h3>
<p>
JaCoCo es la herramienta utilizada para medir la cobertura del código. Permite identificar qué partes del sistema han sido ejecutadas durante las pruebas, facilitando la detección de código no cubierto.
</p>

<p>
Tras la ejecución de los tests, JaCoCo genera un informe visual accesible en:
</p>
<pre><code>target/site/jacoco/index.html</code></pre>
<p>
Este informe muestra métricas como líneas cubiertas, ramas ejecutadas y métodos testados, permitiendo evaluar la calidad del testing realizado.
</p>
<img width="1441" height="283" alt="Captura de pantalla 2026-05-29 194653" src="https://github.com/user-attachments/assets/876132cb-02d1-408b-b744-463dbfce2bd6" />

<h1>Diseño de pruebas</h1>

<p>Se ha priorizado el testing de la capa de dominio (gestores), ya que contienen la lógica principal del sistema.
También se han desarrollado pruebas para la capa de presentación, verificando el flujo de interacción usuario-sistema</p>
<p>Las entidades no han sido testeadas en su totalidad. Solo han sido testeadas aquellas entidades que tienen operaciones mas alla de getters y setters</p>

<h2>1.1 — GestorUsuarios</h2>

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


<h2>1.2 — GestorInmuebles</h2>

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


<h2>1.3 — GestorBusquedas</h2>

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


<h2>1.4 — GestorReservas</h2>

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


<h2>1.5 — GestorNotificaciones</h2>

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


<h2>1.6 — GestorPagos</h2>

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

<h2>2.1 — Entidad Reserva</h2>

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

<h2>3.1 — VentanaRegistro</h2>

<h3>Clases de equivalencia</h3>
<ul>
  <li>Registro de propietario con datos válidos → registro exitoso.</li>
  <li>Registro de propietario con login existente → error.</li>
  <li>Registro de inquilino con datos válidos → registro exitoso.</li>
  <li>Registro de inquilino con login existente → error.</li>
  <li>Acceso a formularios → se muestra la vista correspondiente.</li>
</ul>

<h3>Valores límite</h3>
<ul>
  <li>Campos de usuario vacíos.</li>
  <li>Login nulo.</li>
  <li>Contraseña vacía.</li>
</ul>

<h3>Conjetura de errores</h3>
<ul>
  <li>No validar adecuadamente los campos.</li>
  <li>No controlar usuarios duplicados en el registro.</li>
  <li>Errores al redirigir vistas tras el registro.</li>
  <li>No asignar correctamente los atributos al modelo.</li>
</ul>


<h2>3.2 — VentanaBusqueda</h2>

<h3>Clases de equivalencia</h3>
<ul>
  <li>Fechas válidas → búsqueda realizada correctamente.</li>
  <li>Fechas inválidas (inicio mayor que fin) → error.</li>
  <li>Búsqueda con filtros (directa, política) → filtrado aplicado.</li>
  <li>Añadir favorito con usuario autenticado → éxito o error.</li>
  <li>Usuario no autenticado → redirección a login.</li>
</ul>

<h3>Valores límite</h3>
<ul>
  <li>Fecha inicio igual a fecha fin.</li>
  <li>Parámetros opcionales nulos (directa, política).</li>
  <li>Lista de resultados vacía.</li>
  <li>Principal nulo.</li>
</ul>

<h3>Conjetura de errores</h3>
<ul>
  <li>Error en validación de fechas.</li>
  <li>NullPointerException si principal es null.</li>
  <li>No controlar correctamente listas vacías.</li>
  <li>Error al asignar resultados al modelo.</li>
</ul>


<h2>3.3 — VentanaAltaInmuebles</h2>

<h3>Clases de equivalencia</h3>
<ul>
  <li>Registro de inmueble con datos válidos → éxito.</li>
  <li>Registro fallido → devuelve error.</li>
  <li>Obtención de inmuebles del propietario → lista devuelta.</li>
  <li>Alta de disponibilidad.</li>
  <li>Eliminación de inmueble → redirección correcta.</li>
</ul>

<h3>Valores límite</h3>
<ul>
  <li>Inmueble nulo.</li>
  <li>ID de inmueble inválido.</li>
  <li>Lista de inmuebles vacía.</li>
  <li>Disponibilidad sin valores.</li>
</ul>

<h3>Conjetura de errores</h3>
<ul>
  <li>No validar correctamente el usuario autenticado.</li>
  <li>Errores al acceder al principal.</li>
  <li>No comprobar resultados de operaciones del gestor.</li>
  <li>Fallos al añadir datos al modelo.</li>
</ul>


<h2>3.4 — VentanaReservas</h2>

<h3>Clases de equivalencia</h3>
<ul>
  <li>Reserva directa → redirección a pago.</li>
  <li>Reserva no directa → creación de solicitud.</li>
  <li>Solicitud creada correctamente → mensaje de éxito.</li>
  <li>Solicitud fallida → mensaje de error.</li>
  <li>Principal nulo → redirección a login.</li>
  <li>Obtención de reservas → lista devuelta.</li>
</ul>

<h3>Valores límite</h3>
<ul>
  <li>ID de disponibilidad inválido.</li>
  <li>Principal nulo.</li>
  <li>Lista de reservas vacía.</li>
  <li>Lista de solicitudes vacía.</li>
</ul>

<h3>Conjetura de errores</h3>
<ul>
  <li>No controlar correctamente el flujo de reserva directa.</li>
  <li>No validar usuario autenticado.</li>
  <li>Errores en las redirecciones.</li>
  <li>No manejar correctamente listas vacías o nulas.</li>
</ul>


<h2>3.5 — VentanaPago</h2>

<h3>Clases de equivalencia</h3>
<ul>
  <li>Mostrar formulario con disponibilidad válida → éxito.</li>
  <li>Realizar pago con usuario autenticado → redirección correcta.</li>
  <li>Principal nulo -> Redirección a login</li>
</ul>

<h3>Valores límite</h3>
<ul>
  <li>ID de disponibilidad inválido.</li>
  <li>Método de pago nulo.</li>
  <li>Principal nulo.</li>
</ul>

<h3>Conjetura de errores</h3>
<ul>
  <li>No validar disponibilidad antes de mostrar formulario.</li>
  <li>No comprobar usuario autenticado.</li>
  <li>Errores en la ejecución del pago.</li>
  <li>Falta de control en redirecciones.</li>
</ul>


<h2>3.6 — VentanaConfirmacionReservas</h2>

<h3>Clases de equivalencia</h3>
<ul>
  <li>Solicitud existente → se muestra correctamente.</li>
  <li>Solicitud inexistente → posible valor nulo.</li>
</ul>

<h3>Valores límite</h3>
<ul>
  <li>ID de solicitud negativo.</li>
  <li>ID de solicitud inexistente.</li>
  <li>Objeto solicitud nulo.</li>
</ul>

<h3>Conjetura de errores</h3>
<ul>
  <li>No controlar solicitud nula puede producir errores en la vista.</li>
  <li>Errores al acceder al modelo si no se asigna correctamente.</li>
  <li>Falta de validación en identificadores.</li>
</ul>

<h2>4.1 — GestorBD</h2>

<h3>Clases de equivalencia</h3>
<ul>
  <li>Operación select con entidad existente → devuelve objeto.</li>
  <li>Operación select con entidad inexistente → devuelve null.</li>
  <li>selectAll con resultados → devuelve lista de entidades.</li>
  <li>selectAll sin resultados → devuelve lista vacía.</li>
  <li>insert de entidad válida → persistencia ejecutada.</li>
  <li>update de entidad → devuelve entidad actualizada.</li>
  <li>delete con entidad gestionada → eliminación directa.</li>
  <li>delete con entidad no gestionada → merge + eliminación.</li>
  <li>deleteById con id existente → entidad eliminada.</li>
  <li>deleteById con id inexistente → no se realiza operación.</li>
</ul>

<h3>Valores límite</h3>
<ul>
  <li>ID nulo.</li>
  <li>ID inexistente.</li>
  <li>Entidad nula.</li>
  <li>Lista de entidades vacía.</li>
</ul>

<h3>Conjetura de errores</h3>
<ul>
  <li>NullPointerException si se utiliza una entidad nula.</li>
  <li>Error en eliminación de entidades no gestionadas.</li>
  <li>Fallo en consultas si la clase de entidad no está bien definida.</li>
  <li>Problemas en persistencia si el contexto no está inicializado.</li>
</ul>


<h2>4.2 — EntityDAO</h2>

<h3>Clases de equivalencia</h3>
<ul>
  <li>Delegación correcta a GestorBD en todas las operaciones.</li>
  <li>select devuelve entidad o null.</li>
  <li>selectAll devuelve lista con resultados o vacía.</li>
  <li>insert ejecutado correctamente.</li>
  <li>update devuelve entidad modificada.</li>
  <li>delete elimina entidad.</li>
  <li>deleteById elimina entidad por identificador.</li>
</ul>

<h3>Valores límite</h3>
<ul>
  <li>ID nulo.</li>
  <li>Entidad nula.</li>
  <li>Lista vacía.</li>
</ul>

<h3>Conjetura de errores</h3>
<ul>
  <li>No inicialización de GestorBD puede provocar fallos.</li>
  <li>Error en el tipo genérico puede causar problemas en ejecución.</li>
  <li>Delegación incorrecta de operaciones.</li>
</ul>


<h2>4.3 — UsuarioDAO</h2>

<h3>Clases de equivalencia</h3>
<ul>
  <li>Usuario existente con login → devuelve usuario.</li>
  <li>Usuario inexistente → devuelve null.</li>
  <li>Consulta válida → devuelve resultado correcto.</li>
  <li>Consulta sin resultados → lista vacía transformada en null.</li>
</ul>

<h3>Valores límite</h3>
<ul>
  <li>Login nulo.</li>
  <li>Login vacío.</li>
  <li>Resultado de consulta vacío.</li>
</ul>

<h3>Conjetura de errores</h3>
<ul>
  <li>Query mal construida puede devolver resultados incorrectos.</li>
  <li>No controlar resultado vacío puede provocar errores posteriores.</li>
  <li>Problemas en parámetros de consulta.</li>
</ul>


<h2>4.4 — InmuebleDAO</h2>

<h3>Clases de equivalencia</h3>
<ul>
  <li>Búsqueda de inmuebles disponibles con resultados → lista con elementos.</li>
  <li>Búsqueda sin resultados → lista vacía.</li>
  <li>Consulta por propietario con resultados → lista de inmuebles.</li>
  <li>Consulta sin coincidencias → lista vacía.</li>
</ul>

<h3>Valores límite</h3>
<ul>
  <li>Fechas de búsqueda nulas.</li>
  <li>Fechas iguales.</li>
  <li>Propietario nulo.</li>
  <li>Lista de resultados vacía.</li>
</ul>

<h3>Conjetura de errores</h3>
<ul>
  <li>Errores en las condiciones de fechas pueden devolver resultados incorrectos.</li>
  <li>Problemas en el JOIN con disponibilidades.</li>
  <li>Query mal construida (nombre de atributos incorrectos).</li>
  <li>No controlar listas vacías.</li>
</ul>


<h2>4.5 — ReservaDAO</h2>

<h3>Clases de equivalencia</h3>
<ul>
  <li>Inquilino con reservas → devuelve lista de reservas.</li>
  <li>Inquilino sin reservas → lista vacía.</li>
  <li>Consulta válida → resultados correctos.</li>
</ul>

<h3>Valores límite</h3>
<ul>
  <li>Inquilino nulo.</li>
  <li>Lista de resultados vacía.</li>
</ul>

<h3>Conjetura de errores</h3>
<ul>
  <li>Parámetro inquilino no válido en query.</li>
  <li>Error en la consulta puede generar resultados incorrectos.</li>
  <li>No controlar posibles valores null.</li>
</ul>


<h2>4.6 — SolicitudReservaDAO</h2>

<h3>Clases de equivalencia</h3>
<ul>
  <li>Propietario con solicitudes → lista con resultados.</li>
  <li>Propietario sin solicitudes → lista vacía.</li>
  <li>Consulta válida → resultados correctos.</li>
</ul>

<h3>Valores límite</h3>
<ul>
  <li>Propietario nulo.</li>
  <li>Lista vacía.</li>
</ul>

<h3>Conjetura de errores</h3>
<ul>
  <li>Error en la relación inmueble-propietario en la query.</li>
  <li>Problemas en parámetros de consulta.</li>
  <li>Resultados incorrectos si la relación no está bien definida.</li>
</ul>

<h1>Casos de prueba</h1>

<h2>1.1 — GestorUsuarios</h2>

<table>
<tr>
<th>ID</th>
<th>Caso de Prueba</th>
<th>Entrada</th>
<th>Resultado Esperado</th>
</tr>

<tr>
<td>GU-01</td>
<td>Registrar propietario existente</td>
<td>Usuario ya registrado</td>
<td>Error de registro</td>
</tr>

<tr>
<td>GU-02</td>
<td>Registrar propietario válido</td>
<td>Datos correctos</td>
<td>Propietario creado</td>
</tr>

<tr>
<td>GU-03</td>
<td>Registrar inquilino válido</td>
<td>Datos correctos</td>
<td>Inquilino creado</td>
</tr>
</table>

<h2>1.2 — GestorInmuebles</h2>

<table>
<tr>
<th>ID</th>
<th>Caso de Prueba</th>
<th>Entrada</th>
<th>Resultado Esperado</th>
</tr>

<tr>
<td>GI-01</td>
<td>Registrar inmueble con usuario inexistente</td>
<td>ID usuario inválido</td>
<td>Error</td>
</tr>

<tr>
<td>GI-02</td>
<td>Registrar inmueble con usuario no propietario</td>
<td>Usuario inquilino</td>
<td>Error</td>
</tr>

<tr>
<td>GI-03</td>
<td>Registrar inmueble válido</td>
<td>Propietario válido</td>
<td>Inmueble registrado</td>
</tr>

<tr>
<td>GI-04</td>
<td>Obtener inmuebles de usuario inexistente</td>
<td>ID inválido</td>
<td>Error</td>
</tr>

<tr>
<td>GI-05</td>
<td>Añadir disponibilidad a inmueble inexistente</td>
<td>ID inmueble inválido</td>
<td>Error</td>
</tr>

<tr>
<td>GI-06</td>
<td>Añadir disponibilidad válida</td>
<td>Datos correctos</td>
<td>Disponibilidad añadida</td>
</tr>

<tr>
<td>GI-07</td>
<td>Eliminar inmueble</td>
<td>Inmueble existente</td>
<td>Inmueble eliminado</td>
</tr>
</table>

<h2>1.3 — GestorBusquedas</h2>

<table>
<tr>
<th>ID</th>
<th>Caso de Prueba</th>
<th>Entrada</th>
<th>Resultado Esperado</th>
</tr>

<tr>
<td>GB-01</td>
<td>Buscar con fechas inválidas</td>
<td>Fecha inicio mayor que fecha fin</td>
<td>Error</td>
</tr>

<tr>
<td>GB-02</td>
<td>Buscar inmueble disponible</td>
<td>Fechas válidas</td>
<td>Resultados encontrados</td>
</tr>

<tr>
<td>GB-03</td>
<td>Buscar sin coincidencias</td>
<td>Fechas válidas</td>
<td>Lista vacía</td>
</tr>

<tr>
<td>GB-04</td>
<td>Añadir favorito con usuario inexistente</td>
<td>Usuario inválido</td>
<td>Error</td>
</tr>

<tr>
<td>GB-05</td>
<td>Añadir favorito con usuario no inquilino</td>
<td>Propietario</td>
<td>Error</td>
</tr>

<tr>
<td>GB-06</td>
<td>Añadir favorito con inmueble inexistente</td>
<td>Inmueble inválido</td>
<td>Error</td>
</tr>

<tr>
<td>GB-07</td>
<td>Añadir favorito correctamente</td>
<td>Datos válidos</td>
<td>Favorito añadido</td>
</tr>

<tr>
<td>GB-08</td>
<td>Obtener favoritos</td>
<td>Usuario válido</td>
<td>Lista obtenida</td>
</tr>
</table>

<h2>1.4 — GestorReservas</h2>

<table>
<tr>
<th>ID</th>
<th>Caso de Prueba</th>
<th>Entrada</th>
<th>Resultado Esperado</th>
</tr>

<tr>
<td>GR-01</td>
<td>Crear reserva con disponibilidad inexistente</td>
<td>ID inválido</td>
<td>Error</td>
</tr>

<tr>
<td>GR-02</td>
<td>Crear reserva con usuario no inquilino</td>
<td>Propietario</td>
<td>Error</td>
</tr>

<tr>
<td>GR-03</td>
<td>Crear reserva válida</td>
<td>Datos correctos</td>
<td>Reserva creada</td>
</tr>

<tr>
<td>GR-04</td>
<td>Crear solicitud con disponibilidad inexistente</td>
<td>ID inválido</td>
<td>Error</td>
</tr>

<tr>
<td>GR-05</td>
<td>Crear solicitud con usuario inexistente</td>
<td>Usuario inválido</td>
<td>Error</td>
</tr>

<tr>
<td>GR-06</td>
<td>Crear solicitud con usuario no inquilino</td>
<td>Propietario</td>
<td>Error</td>
</tr>

<tr>
<td>GR-07</td>
<td>Crear solicitud válida</td>
<td>Datos correctos</td>
<td>Solicitud creada</td>
</tr>

<tr>
<td>GR-08</td>
<td>Reserva directa permitida</td>
<td>Disponibilidad directa</td>
<td>Reserva creada</td>
</tr>

<tr>
<td>GR-09</td>
<td>Reserva directa no permitida</td>
<td>Solicitud previa requerida</td>
<td>Operación rechazada</td>
</tr>

<tr>
<td>GR-10</td>
<td>Obtener reservas siendo inquilino</td>
<td>Usuario válido</td>
<td>Lista de reservas</td>
</tr>
</table>

<h2>1.5 — GestorPagos</h2>

<table>
<tr>
<th>ID</th>
<th>Caso de Prueba</th>
<th>Entrada</th>
<th>Resultado Esperado</th>
</tr>

<tr>
<td>GP-01</td>
<td>Pago de reserva inexistente</td>
<td>ID inválido</td>
<td>Error</td>
</tr>

<tr>
<td>GP-02</td>
<td>Pago con usuario inexistente</td>
<td>Usuario inválido</td>
<td>Error</td>
</tr>

<tr>
<td>GP-03</td>
<td>Pago por usuario no inquilino</td>
<td>Propietario</td>
<td>Error</td>
</tr>

<tr>
<td>GP-04</td>
<td>Pago correcto</td>
<td>Datos válidos</td>
<td>Pago registrado</td>
</tr>
</table>

<h2>1.6 — GestorNotificaciones</h2>

<table>
<tr>
<th>ID</th>
<th>Caso de Prueba</th>
<th>Entrada</th>
<th>Resultado Esperado</th>
</tr>

<tr>
<td>GN-01</td>
<td>Obtener solicitudes con usuario inexistente</td>
<td>Usuario inválido</td>
<td>Error</td>
</tr>

<tr>
<td>GN-02</td>
<td>Obtener solicitudes con usuario no propietario</td>
<td>Inquilino</td>
<td>Error</td>
</tr>

<tr>
<td>GN-03</td>
<td>Obtener solicitudes válidas</td>
<td>Propietario válido</td>
<td>Lista obtenida</td>
</tr>

<tr>
<td>GN-04</td>
<td>Obtener solicitud concreta</td>
<td>ID solicitud válido</td>
<td>Solicitud encontrada</td>
</tr>
</table>

<h2>3.1 — VentanaRegistro</h2>

<table>
<tr>
<th>ID</th>
<th>Caso de Prueba</th>
<th>Entrada</th>
<th>Resultado Esperado</th>
</tr>

<tr>
<td>VR-01</td>
<td>Mostrar pantalla registro</td>
<td>Abrir vista</td>
<td>Vista cargada</td>
</tr>

<tr>
<td>VR-02</td>
<td>Mostrar formulario propietario</td>
<td>Seleccionar propietario</td>
<td>Formulario mostrado</td>
</tr>

<tr>
<td>VR-03</td>
<td>Registrar propietario válido</td>
<td>Datos válidos</td>
<td>Registro correcto</td>
</tr>

<tr>
<td>VR-04</td>
<td>Registrar propietario con error</td>
<td>Datos inválidos</td>
<td>Mensaje de error</td>
</tr>

<tr>
<td>VR-05</td>
<td>Mostrar formulario inquilino</td>
<td>Seleccionar inquilino</td>
<td>Formulario mostrado</td>
</tr>

<tr>
<td>VR-06</td>
<td>Registrar inquilino válido</td>
<td>Datos válidos</td>
<td>Registro correcto</td>
</tr>

<tr>
<td>VR-07</td>
<td>Mostrar login</td>
<td>Navegación</td>
<td>Vista login mostrada</td>
</tr>
</table>

<h2>3.2 — VentanaBusqueda</h2>

<table>
<tr>
<th>ID</th>
<th>Caso de Prueba</th>
<th>Entrada</th>
<th>Resultado Esperado</th>
</tr>

<tr>
<td>VB-01</td>
<td>Mostrar búsqueda</td>
<td>Abrir vista</td>
<td>Vista cargada</td>
</tr>

<tr>
<td>VB-02</td>
<td>Buscar con fechas inválidas</td>
<td>Fechas incorrectas</td>
<td>Error</td>
</tr>

<tr>
<td>VB-03</td>
<td>Buscar correctamente</td>
<td>Fechas válidas</td>
<td>Resultados mostrados</td>
</tr>

<tr>
<td>VB-04</td>
<td>Añadir favorito sin sesión</td>
<td>Usuario null</td>
<td>Error</td>
</tr>

<tr>
<td>VB-05</td>
<td>Añadir favorito válido</td>
<td>Datos válidos</td>
<td>Favorito añadido</td>
</tr>

<tr>
<td>VB-06</td>
<td>Ver favoritos</td>
<td>Usuario válido</td>
<td>Lista mostrada</td>
</tr>
</table>


<h2>3.3 — VentanaAltaInmuebles</h2>

<table>
<tr>
<th>ID</th>
<th>Caso de Prueba</th>
<th>Entrada</th>
<th>Resultado Esperado</th>
</tr>

<tr>
<td>VAI-01</td>
<td>Mostrar formulario inmueble</td>
<td>Abrir vista</td>
<td>Formulario mostrado</td>
</tr>

<tr>
<td>VAI-02</td>
<td>Registrar inmueble</td>
<td>Datos válidos</td>
<td>Inmueble registrado</td>
</tr>

<tr>
<td>VAI-03</td>
<td>Mostrar mis inmuebles</td>
<td>Usuario válido</td>
<td>Lista mostrada</td>
</tr>

<tr>
<td>VAI-04</td>
<td>Mostrar formulario disponibilidad</td>
<td>Selección inmueble</td>
<td>Formulario mostrado</td>
</tr>

<tr>
<td>VAI-05</td>
<td>Registrar disponibilidad</td>
<td>Datos válidos</td>
<td>Disponibilidad añadida</td>
</tr>

<tr>
<td>VAI-06</td>
<td>Eliminar inmueble</td>
<td>Inmueble existente</td>
<td>Eliminado</td>
</tr>
</table>

<h2>3.4 — VentanaReservas</h2>

<table>
<tr>
<th>ID</th>
<th>Caso de Prueba</th>
<th>Entrada</th>
<th>Resultado Esperado</th>
</tr>

<tr>
<td>VRE-01</td>
<td>Mostrar formulario reserva</td>
<td>Abrir vista</td>
<td>Vista cargada</td>
</tr>

<tr>
<td>VRE-02</td>
<td>Reservar sin sesión</td>
<td>Usuario null</td>
<td>Error</td>
</tr>

<tr>
<td>VRE-03</td>
<td>Reserva directa</td>
<td>Datos válidos</td>
<td>Reserva creada</td>
</tr>

<tr>
<td>VRE-04</td>
<td>Solicitud correcta</td>
<td>Datos válidos</td>
<td>Solicitud enviada</td>
</tr>

<tr>
<td>VRE-05</td>
<td>Solicitud con error</td>
<td>Datos inválidos</td>
<td>Error mostrado</td>
</tr>

<tr>
<td>VRE-06</td>
<td>Mostrar reservas</td>
<td>Usuario válido</td>
<td>Reservas mostradas</td>
</tr>

<tr>
<td>VRE-07</td>
<td>Ver solicitudes</td>
<td>Propietario válido</td>
<td>Solicitudes mostradas</td>
</tr>
</table>

<h2>3.5 — VentanaPago</h2>

<table>
<tr>
<th>ID</th>
<th>Caso de Prueba</th>
<th>Entrada</th>
<th>Resultado Esperado</th>
</tr>

<tr>
<td>VP-01</td>
<td>Mostrar formulario pago</td>
<td>Abrir vista</td>
<td>Formulario mostrado</td>
</tr>

<tr>
<td>VP-02</td>
<td>Completar pago</td>
<td>Datos válidos</td>
<td>Pago realizado</td>
</tr>
</table>

<h2>3.6 — VentanaConfirmacionReservas</h2>

<table>
<tr>
<th>ID</th>
<th>Caso de Prueba</th>
<th>Entrada</th>
<th>Resultado Esperado</th>
</tr>

<tr>
<td>VCR-01</td>
<td>Mostrar solicitud de reserva</td>
<td>Abrir vista</td>
<td>Solicitud mostrada</td>
</tr>
</table>

<h2>4.1 — GestorBD</h2>
<table>
  <tr><th>ID</th><th>Caso de Prueba</th><th>Entrada</th><th>Resultado Esperado</th></tr>
  <tr><td>GBD-01</td><td>Seleccionar entidad existente</td><td>ID válido</td><td>Objeto entidad retornado</td></tr>
  <tr><td>GBD-02</td><td>Seleccionar entidad inexistente</td><td>ID no registrado</td><td>null</td></tr>
  <tr><td>GBD-03</td><td>Listar todas las entidades (lleno)</td><td>BD con datos</td><td>Lista con elementos</td></tr>
  <tr><td>GBD-04</td><td>Listar todas las entidades (vacío)</td><td>BD vacía</td><td>Lista vacía</td></tr>
  <tr><td>GBD-05</td><td>Insertar entidad válida</td><td>Objeto nuevo</td><td>Persistencia confirmada</td></tr>
  <tr><td>GBD-06</td><td>Actualizar entidad</td><td>Objeto con cambios</td><td>Entidad actualizada</td></tr>
  <tr><td>GBD-07</td><td>Eliminar por ID existente</td><td>ID válido</td><td>Objeto eliminado</td></tr>
  <tr><td>GBD-08</td><td>Eliminar por ID inexistente</td><td>ID inválido</td><td>Sin cambios</td></tr>
</table>

<h2>4.2 — EntityDAO</h2>
<table>
  <tr><th>ID</th><th>Caso de Prueba</th><th>Entrada</th><th>Resultado Esperado</th></tr>
  <tr><td>EDAO-01</td><td>Delegar selección a GestorBD</td><td>ID válido</td><td>Entidad retornada</td></tr>
  <tr><td>EDAO-02</td><td>Delegar inserción</td><td>Objeto entidad</td><td>Operación ejecutada</td></tr>
  <tr><td>EDAO-03</td><td>Delegar eliminación</td><td>ID válido</td><td>Entidad eliminada</td></tr>
</table>

<h2>4.3 — UsuarioDAO</h2>
<table>
  <tr><th>ID</th><th>Caso de Prueba</th><th>Entrada</th><th>Resultado Esperado</th></tr>
  <tr><td>UDAO-01</td><td>Buscar usuario por login existente</td><td>Login registrado</td><td>Objeto Usuario retornado</td></tr>
  <tr><td>UDAO-02</td><td>Buscar usuario por login inexistente</td><td>Login no registrado</td><td>null</td></tr>
  <tr><td>UDAO-03</td><td>Buscar con login nulo</td><td>null</td><td>Error / null</td></tr>
</table>

<h2>4.4 — InmuebleDAO</h2>
<table>
  <tr><th>ID</th><th>Caso de Prueba</th><th>Entrada</th><th>Resultado Esperado</th></tr>
  <tr><td>IDAO-01</td><td>Buscar disponibles con resultados</td><td>Fechas rango válido</td><td>Lista de inmuebles</td></tr>
  <tr><td>IDAO-02</td><td>Buscar disponibles sin resultados</td><td>Fechas sin inmuebles</td><td>Lista vacía</td></tr>
  <tr><td>IDAO-03</td><td>Buscar inmuebles por propietario</td><td>ID propietario</td><td>Lista de inmuebles</td></tr>
  <tr><td>IDAO-04</td><td>Buscar inmuebles propietario sin datos</td><td>Propietario nuevo</td><td>Lista vacía</td></tr>
</table>

<h2>4.5 — ReservaDAO</h2>
<table>
  <tr><th>ID</th><th>Caso de Prueba</th><th>Entrada</th><th>Resultado Esperado</th></tr>
  <tr><td>RDAO-01</td><td>Obtener reservas de inquilino</td><td>ID inquilino con reservas</td><td>Lista de reservas</td></tr>
  <tr><td>RDAO-02</td><td>Obtener reservas de inquilino nuevo</td><td>ID inquilino sin reservas</td><td>Lista vacía</td></tr>
  <tr><td>RDAO-03</td><td>Buscar reserva inexistente</td><td>ID inválido</td><td>null</td></tr>
</table>

<h2>4.6 — SolicitudReservaDAO</h2>
<table>
  <tr><th>ID</th><th>Caso de Prueba</th><th>Entrada</th><th>Resultado Esperado</th></tr>
  <tr><td>SDAO-01</td><td>Obtener solicitudes propietario</td><td>Propietario con solicitudes</td><td>Lista de solicitudes</td></tr>
  <tr><td>SDAO-02</td><td>Obtener solicitudes propietario sin datos</td><td>Propietario sin inmuebles</td><td>Lista vacía</td></tr>
  <tr><td>SDAO-03</td><td>Consulta solicitud por ID</td><td>ID válido</td><td>Solicitud encontrada</td></tr>
</table>

</body></html><!--EndFragment-->
</body>
</html>