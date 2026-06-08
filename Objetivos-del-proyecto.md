<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Objetivos del Proyecto</h1>
<h2>Objetivo General</h2>
<p>Desarrollar una aplicación web que permita gestionar el alquiler de inmuebles, conectando a <strong>propietarios</strong> e <strong>inquilinos</strong> a través de una plataforma intuitiva, segura y funcional, con búsqueda avanzada y pago integrado.</p>
<hr>
<h2>Objetivos Funcionales</h2>
<p>Los objetivos funcionales definen qué debe hacer el sistema.</p>
<h3>Gestión de Usuarios</h3>
<ul>
<li>Permitir el registro de usuarios como propietario o inquilino.</li>
<li>Implementar un sistema de autenticación segura(login/logout) mediante Spring Security.</li>
<li>Permitir la gestión del perfil de usuario.</li>
</ul>
<h3>Funcionalidades del Propietario</h3>
<ul>
<li>Permitir al propietario dar de alta inmuebles con sus datos y características.</li>
<li>Permitir la edición y eliminación de propiedades publicadas.</li>
<li>Mostrar al propietario las reservas recibidas sobre sus inmuebles.</li>
</ul>
<h3>Funcionalidades del Inquilino</h3>
<ul>
<li>Permitir al inquilino uscar alojamientos disponibles.</li>
<li>Implementar filtros avanzados de búsqueda (precio, ubicación, características, etc.).</li>
<li>Permitir al inquilino reservar una propiedad seleccionada.</li>
<li>Integrar un sistema de pago dentro de la aplicación.</li>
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
<p>Este proyecto es un trabajo universitario para la asignatura de Ingeniería del Software 2. El alcance está limitado a un entorno de desarrollo local y no contempla despliegue en producción ni en la nube.</p></body></html><!--EndFragment-->
</body>
</html>