<h1>Metodología de Desarrollo</h1>

<h2>Enfoque general</h2>

<p>
El desarrollo del proyecto se ha llevado a cabo siguiendo una metodología ágil inspirada en Scrum, basada en la división del trabajo en sprints iterativos e incrementales. 
Este enfoque ha permitido desarrollar el sistema de forma progresiva, validando continuamente las funcionalidades implementadas y facilitando la adaptación a cambios durante el proceso.
</p>

<p>
Cada sprint ha tenido como objetivo la implementación de un conjunto concreto de funcionalidades, así como la mejora continua del sistema mediante revisiones de código y pruebas.
</p>

<hr>

<h2>Gestión del desarrollo mediante Sprints</h2>

<p>
El desarrollo se ha dividido en varios sprints, cada uno con objetivos específicos relacionados con distintas fases del sistema:
</p>

<ul>
  <li><b>Sprint 1:</b> Creación de la estructura del proyecto e implementación de registro/inicio de sesión usuarios.</li>
  <li><b>Sprint 2:</b> Desarrollo de la lógica básica del sistema (gestión de inmuebles y busqueda de inmuebles).</li>
  <li><b>Sprint 3:</b> Desarrollo de búsqueda avanzada con filtros mas especificos e inicio del sistema de reservas.</li>
  <li><b>Sprint 4:</b> Implementación de funcionalidades finales, sistema de pagos, mejora del frontend y revisión del código.</li>
  <li><b>Sprint 5:</b> Testing, control de calidad mediante herramientas automáticas y proceso de mantenimiento.</li>
</ul>

<p>
Cada sprint ha finalizado con la integración de los cambios en el repositorio y la verificación del correcto funcionamiento del sistema.
</p>

<hr>

<h2>Control de versiones</h2>

<p>
Se ha utilizado Git como sistema de control de versiones, organizando el desarrollo mediante el uso de ramas para separar diferentes fases del proyecto.
</p>

<ul>
  <li><b>Rama principal (master):</b> contiene la versión estable del sistema.</li>
  <li><b>Ramas de desarrollo:</b> utilizadas para implementar funcionalidades y realizar pruebas.</li>
  <li><b>Rama release:</b> creada para la preparación de la versión final del sistema (v1.0.0).</li>
</ul>

<p>
Este enfoque permite trabajar de forma organizada, evitando conflictos y asegurando la estabilidad del sistema en cada fase.
</p>

<hr>

<h2>Gestión de incidencias (Issues)</h2>

<p>
La gestión del trabajo se ha realizado mediante el uso de issues en GitHub, donde cada tarea o mejora se ha definido como una incidencia independiente.
</p>

<p>
Estas incidencias han sido clasificadas según su naturaleza:
</p>

<ul>
  <li><b>Enhancement:</b> nuevas funcionalidades.</li>
  <li><b>Bug:</b> corrección de errores.</li>
  <li><b>Documentation:</b> tareas relacionadas con la documentación.</li>
  <li><b>Review:</b> revisión y mejora del código.</li>
  <li><b>Quality:</b> tareas de mejora de calidad (SonarQube).</li>
  <li><b>Testing:</b> pruebas de software.</li>
</ul>

<p>
Esto ha permitido organizar el trabajo del equipo y hacer un seguimiento claro del progreso en cada sprint.
</p>

<hr>

<h2>Proceso de testing</h2>

<p>
Se ha aplicado una estrategia de testing basada en pruebas unitarias para garantizar el correcto funcionamiento del sistema. 
Las pruebas se han centrado principalmente en la lógica de negocio y en la interacción entre componentes.
</p>

<p>
Para ello se han utilizado herramientas como JUnit y Mockito, permitiendo aislar las dependencias y verificar el comportamiento de cada módulo.
</p>

<hr>

<h2>Control de calidad</h2>

<p>
El control de calidad se ha realizado mediante el uso de herramientas como JaCoCo y SonarQube.
</p>

<ul>
  <li><b>JaCoCo:</b> utilizado para medir la cobertura de código.</li>
  <li><b>SonarQube:</b> empleado para detectar errores, problemas de calidad y mejorar la mantenibilidad del código.</li>
</ul>

<p>
A partir de los resultados obtenidos se han identificado diferentes tipos de issues (intencionalidad, consistencia, adaptabilidad y responsabilidad), que han sido utilizados como base para definir el plan de mantenimiento.
</p>

<hr>

<h2>Proceso de mantenimiento</h2>

<p>
Tras la finalización del desarrollo, se ha llevado a cabo un proceso de mantenimiento centrado en la mejora de la calidad del sistema.
</p>

<p>
Este proceso ha incluido:
</p>

<ul>
  <li>Mantenimiento correctivo: corrección de errores detectados.</li>
  <li>Mantenimiento perfectivo: mejora del código para aumentar su legibilidad y mantenibilidad.</li>
  <li>Mantenimiento preventivo: incorporación de mejoras para evitar futuros problemas.</li>
</ul>

<p>
El mantenimiento se ha realizado en una rama específica del repositorio, permitiendo aplicar los cambios de forma controlada antes de su integración en la rama principal.
</p>

<hr>

<h2>Conclusión</h2>

<p>
La utilización de una metodología ágil, junto con herramientas de control de calidad y buenas prácticas de desarrollo, ha permitido construir un sistema robusto, modular y mantenible.
</p>

<p>
Además, el uso de sprints, control de versiones y testing ha facilitado la detección temprana de errores y la mejora continua del software, asegurando un producto final de calidad.
</p>
