<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Objetivos del Proyecto</h1>
<h2>Objetivo General</h2>
<p>Desarrollar una aplicación web que permita gestionar el alquiler de inmuebles, conectando a <strong>propietarios</strong> e <strong>inquilinos</strong> a través de una plataforma intuitiva, segura y funcional, con búsqueda avanzada y pago integrado.</p>
<hr>
<h2>Objetivos Funcionales</h2>
<p>Los objetivos funcionales definen <strong>qué debe hacer</strong> el sistema.</p>
<h3>Gestión de Usuarios</h3>
<ul>
<li>Permitir el registro de usuarios como <strong>propietario</strong> o <strong>inquilino</strong>.</li>
<li>Implementar un sistema de <strong>autenticación segura</strong> (login/logout) mediante Spring Security.</li>
<li>Permitir la gestión del perfil de usuario.</li>
</ul>
<h3>Funcionalidades del Propietario</h3>
<ul>
<li>Permitir al propietario <strong>dar de alta inmuebles</strong> con sus datos y características.</li>
<li>Permitir la <strong>edición y eliminación</strong> de propiedades publicadas.</li>
<li>Mostrar al propietario las reservas recibidas sobre sus inmuebles.</li>
</ul>
<h3>Funcionalidades del Inquilino</h3>
<ul>
<li>Permitir al inquilino <strong>buscar alojamientos</strong> disponibles.</li>
<li>Implementar <strong>filtros avanzados</strong> de búsqueda (precio, ubicación, características, etc.).</li>
<li>Permitir al inquilino <strong>reservar una propiedad</strong> seleccionada.</li>
<li>Integrar un sistema de <strong>pago dentro de la aplicación</strong>.</li>
</ul>
<hr>
<h2>Objetivos No Funcionales</h2>
<p>Los objetivos no funcionales definen <strong>cómo debe comportarse</strong> el sistema.</p>

Atributo | Descripción
-- | --
Seguridad | Autenticación y autorización gestionadas con Spring Security. Las contraseñas se almacenan de forma segura.
Usabilidad | Interfaz limpia e intuitiva construida con Thymeleaf y CSS, accesible desde navegador.
Mantenibilidad | Arquitectura en capas (domain, persistence, presentation) que facilita la evolución del código.
Portabilidad | Aplicación ejecutable en cualquier entorno con Java 21 y Maven instalados.
Rendimiento | Uso de Apache Derby como base de datos embebida para agilizar el desarrollo y las pruebas locales.
Escalabilidad | Diseño modular que permite sustituir la base de datos o ampliar funcionalidades sin grandes refactorizaciones.


<hr>
<h2>Alcance del Proyecto</h2>
<p>Este proyecto es un <strong>trabajo universitario</strong> para la asignatura de Ingeniería del Software 2. El alcance está limitado a un entorno de desarrollo local y no contempla despliegue en producción ni en la nube.</p></body></html><!--EndFragment-->
</body>
</html>