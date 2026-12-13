# Política de privacidad — GryphonDev Punto de Venta

Última actualización: 13 de diciembre de 2026

GryphonDev Punto de Venta ("el sistema") es un programa de punto de venta para tiendas, creado por GryphonDev. Esta política explica qué datos usa el sistema y adónde van.

## 1. Los datos de tu negocio quedan en tu computadora
Las ventas, los productos, el stock, la caja, los clientes, los proveedores, los usuarios y la configuración se guardan **solo en la computadora donde está instalado el sistema** (carpeta `%LOCALAPPDATA%\TiendaVapes`). GryphonDev **no recibe, no ve y no guarda** esos datos.

Las contraseñas de los usuarios se guardan cifradas (hash) y nunca salen de la computadora.

## 2. Qué se envía a GryphonDev
Para controlar la licencia de uso y dar soporte, el sistema envía de forma periódica (cada 10 minutos cuando hay internet, y al cerrarse):
- el identificador del equipo (un código generado a partir de Windows, no identifica a una persona);
- el nombre del negocio y su teléfono, tal como están cargados en Configuración;
- el tipo de licencia, los días que le quedan y la versión del sistema;
- si el sistema está abierto o se cerró.

Si usás el botón **«Pedir licencia»**, también se envían el nombre de contacto, el WhatsApp y el comentario que escribas, para que podamos responderte.

Estos datos viajan por el servicio de mensajería ntfy.sh, que los guarda hasta 12 horas, y GryphonDev los usa **solo** para administrar las licencias y contactarte. No se venden ni se comparten con nadie.

## 3. Funciones opcionales que usan servicios externos
Solo funcionan si vos las activás:
- **Avisos por Telegram:** si cargás un bot de Telegram, el sistema le envía a ese chat los avisos que elijas (ventas, caja, stock, etc.). Esos mensajes quedan en Telegram y se rigen por la política de privacidad de Telegram.
- **Acceso remoto con Tailscale:** permite ver el sistema desde otro lugar a través de tu propia cuenta de Tailscale.
- **Copia de seguridad en la nube:** si elegís una carpeta sincronizada (por ejemplo OneDrive o Google Drive), las copias se guardan ahí.

## 4. Conexiones automáticas
- **Renovación de licencia:** el sistema consulta un archivo público de GitHub para saber si hay una licencia nueva para el equipo.
- **Estado de internet:** comprueba la conexión con Google y mide la velocidad con Cloudflare. No se envían datos del negocio.

## 5. Tus derechos
Podés borrar todos los datos desinstalando el sistema y eliminando la carpeta `%LOCALAPPDATA%\TiendaVapes`. Para pedir que se borren los datos de licencia que recibió GryphonDev, escribinos por el mismo medio por el que contrataste el sistema.

## 6. Cambios
Si esta política cambia, se publicará la versión nueva en esta misma página.

© GryphonDev
