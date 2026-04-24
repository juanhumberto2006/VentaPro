🧾 SISTEMA DE VENTAS E INVENTARIO (POS)
Desarrollado en PHP + MySQL bajo arquitectura MVC
🚀 Descripción

Este proyecto es un Sistema de Punto de Venta (POS) desarrollado completamente desde cero utilizando PHP, MySQL y arquitectura MVC, enfocado en la gestión eficiente de ventas, inventario y control administrativo de negocios.

El sistema está diseñado para ofrecer una solución rápida, segura y escalable, permitiendo a pequeñas y medianas empresas llevar un control preciso de sus operaciones comerciales.

⚙️ Tecnologías Utilizadas
💻 PHP (Programación Backend)
🗄️ MySQL (Gestión de Base de Datos)
🧩 Arquitectura MVC
🎨 Bulma CSS (Interfaz moderna y responsiva)
🌐 HTML5 + CSS3 + JavaScript
✨ Características Principales
🛒 Gestión de ventas (POS)
📦 Control de inventario en tiempo real
👥 Administración de usuarios
📊 Reportes básicos de ventas
🔐 Sistema de autenticación
⚡ Interfaz rápida y amigable
🧾 Facturación básica
📦 Instalación

Sigue estos pasos para ejecutar el proyecto en tu entorno local o servidor:

1️⃣ Clonar o copiar el proyecto

Ubica la carpeta del sistema dentro de tu servidor local (por ejemplo: htdocs en XAMPP o www en Laragon).

2️⃣ Configurar la base de datos
Crea una base de datos en MySQL con el nombre que prefieras.
Importa el archivo .sql que se encuentra en la carpeta:
/DB

Puedes usar herramientas como phpMyAdmin, Adminer o cualquier gestor de tu preferencia.

3️⃣ Configuración del servidor

Dirígete al archivo:

/config/server.php

Y configura los siguientes parámetros:

Servidor (localhost)
Usuario de la base de datos
Contraseña
Nombre de la base de datos
4️⃣ Configuración de la aplicación

Edita el archivo:

/config/app.php

Configura lo siguiente:

APP_NAME: Nombre de tu empresa o sistema
APP_URL: URL del proyecto

Ejemplo:

http://localhost/ventas/

o en producción:

https://tudominio.com/ventas/
🔐 Acceso por Defecto
Usuario: Administrador
Contraseña: Administrador

⚠️ Se recomienda cambiar estas credenciales después del primer inicio de sesión.

📁 Estructura del Proyecto

El sistema está organizado bajo el patrón MVC:

/app        → Lógica del sistema (controladores, modelos, vistas)
/config     → Configuración general
/DB         → Base de datos
/public     → Archivos públicos (CSS, JS, imágenes)
🧠 Autor

Desarrollado por:
Wilmer Enrique Maldonado Puello
Tecnólogo en Análisis y Desarrollo de Software

📌 Notas Finales

Este sistema fue desarrollado como proyecto práctico con fines educativos y profesionales. Puede ser adaptado, escalado o mejorado según las necesidades del negocio.
