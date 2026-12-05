# Política de privacidad de PriceWatch

[English](../../PRIVACY.md) · [Türkçe](../tr/PRIVACY.md) · [Deutsch](../de/PRIVACY.md) · **Español** · [Français](../fr/PRIVACY.md) · [Русский](../ru/PRIVACY.md)

_Última actualización: 5 de diciembre de 2026_

PriceWatch es una extensión de Chrome que sigue los precios de los productos en las páginas web que
eliges. Esta política explica qué datos maneja la extensión y adónde van.

_La [versión en inglés](../../PRIVACY.md) es la que prevalece; esta traducción es informativa._

## En resumen

- Sin cuenta, sin inicio de sesión.
- Sin analíticas, sin informes de errores, sin publicidad, sin rastreo.
- PriceWatch no tiene servidor propio. Nunca recibimos tus datos.
- Todo lo que guardas se queda en el almacenamiento local de extensiones de tu navegador.

## Datos guardados en tu dispositivo

PriceWatch guarda lo siguiente únicamente en el almacenamiento local de extensiones de Chrome
(`chrome.storage`) de tu ordenador:

- Los productos que sigues: dirección de la página (URL), el nombre que le diste, la posición del
  precio en la página (un selector CSS), tu precio objetivo, el intervalo de comprobación y tus
  opciones de notificación.
- El historial de precios de cada producto (hasta las últimas 200 comprobaciones).
- Tus categorías y ajustes (idioma, sonido, tiempo de espera predeterminado).
- Si los configuras: el token de tu bot de Telegram y tu ID de chat, la dirección y el token de tu
  servidor Gotify, y la dirección de tu webhook.
- Un identificador aleatorio creado al instalar. Nunca sale de tu dispositivo y hoy no se usa.
- Para resolver problemas, una copia del contenido de la página de la última comprobación de cada
  producto. Esta copia es temporal y se borra al cerrar el navegador.

Estos datos no se sincronizan con tu cuenta de Google ni se nos envían. Al desinstalar la extensión
se eliminan.

## Conexiones de red

PriceWatch se conecta a internet solo para estos fines:

1. **Las páginas de producto que sigues.** Para leer el precio actual, PriceWatch carga cada página
   seguida según el horario que fijes. En el modo rápido la página se descarga sin tus cookies. En
   el modo de página completa la página se abre en una ventana del navegador minimizada, igual que
   si la hubieras visitado, así que la tienda ve una visita normal desde tu navegador, con sus cookies.
2. **Servicios de notificación que configuras tú.** Cuando un precio llega a tu objetivo y los has
   activado, PriceWatch envía un mensaje breve (nombre del producto, precio y dirección de la
   página) directamente desde tu navegador a:
   - Telegram (`api.telegram.org`), mediante tu propio bot,
   - tu propio servidor Gotify,
   - la dirección de webhook que introdujiste (por ejemplo, Discord o Slack).

   Estos servicios los operan terceros con sus propias políticas de privacidad.

PriceWatch no envía nada a ningún otro sitio.

## Permisos

- **El acceso a un sitio** se pide de uno en uno, solo cuando empiezas a seguir un producto en él o
  configuras un servicio de notificación. Puedes revocarlo cuando quieras en los ajustes de
  extensiones de Chrome.
- **Scripting / pestaña activa**: para que puedas elegir el precio en la página que estás viendo y
  para leer el precio en el modo de página completa.
- **Almacenamiento, alarmas**: para guardar tu lista y ejecutar las comprobaciones según el horario.
- **Notificaciones, offscreen**: para mostrar notificaciones del navegador y reproducir el sonido
  de aviso.
- **Menús contextuales**: para la opción «Seguir este precio» del clic derecho.
- **Declarative Net Request**: para quitar la cabecera `Origin` de la extensión en las solicitudes
  enviadas a los servicios de notificación que configuraste, porque algunos servidores rechazan las
  solicitudes que la llevan. No se usa en ningún otro tráfico.

## Menores

PriceWatch no está dirigido a menores y no maneja a sabiendas datos de menores.

## Cambios

Si esta política cambia, la nueva versión se publicará aquí con una nueva fecha.

## Contacto

Abre un issue en este repositorio de GitHub.
