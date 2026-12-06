<p align="center">
  <img src="../../assets/logo/pricewatch-logo-256.png" width="128" alt="Logotipo de PriceWatch">
</p>

<h1 align="center">PriceWatch</h1>

<p align="center">
  <b>Fija tu precio. Nosotros lo vigilamos.</b><br>
  Sigue precios en cualquier tienda online. Fija un objetivo y recibe un aviso cuando baje.<br>
  Sin cuenta. Sin anuncios. Sin rastreo.
</p>

<p align="center">
  <a href="../../README.md">English</a> · <a href="../tr/README.md">Türkçe</a> · <a href="../de/README.md">Deutsch</a> · <b>Español</b> · <a href="../fr/README.md">Français</a> · <a href="../ru/README.md">Русский</a><br>
  <a href="PRIVACY.md">Política de privacidad</a>
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/pricewatch/neabiodpgpebbbjllfcecgjhenglaemb"><img src="https://img.shields.io/badge/A%C3%B1adir%20a%20Chrome-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Añadir a Chrome" height="40"></a>
</p>

## ¿Qué es PriceWatch?

PriceWatch es una extensión de Chrome que vigila los precios de los productos por ti. Haz clic
derecho en un precio de cualquier tienda, indica cuánto estás dispuesto a pagar y PriceWatch
revisará la página en segundo plano. En cuanto el precio baje hasta tu objetivo, te enterarás al
momento.

Funciona en cualquier sitio, no solo en una lista fija de tiendas compatibles: tú señalas el
precio y PriceWatch recuerda dónde está.

## Lo más destacado

- 🎯 **Funciona en cualquier tienda online.** Clic derecho en el precio, lo eliges y listo. Los
  precios divididos (como `100` + `,84` en partes separadas) se reconocen automáticamente.
- ⚡ **Dos modos de escaneo.** Un modo rápido para páginas normales y una carga completa de la
  página para tiendas que muestran el precio con JavaScript. La detección automática elige el adecuado.
- ⏱️ **Tu horario.** Comprobaciones cada pocos minutos o cada pocas horas, por producto.
- 🔔 **Avisos a tu manera.** Un contador rojo en el icono de la barra de herramientas por cada
  bajada que aún no has visto, además de notificación del navegador, sonido (9 para elegir), tu
  propio bot de Telegram, Gotify o un webhook (Discord, Slack y otros).
- 📈 **Historial de precios.** Un gráfico con cada comprobación y la variación porcentual desde la anterior.
- 🗂️ **Categorías.** Agrupa productos en categorías y subcategorías; busca en todo.
- 🔒 **Privacidad desde el diseño.** Sin cuenta, sin analíticas, sin servidor propio. Tu lista se
  queda en tu navegador.
- 🌓 **Claro u oscuro.** Sigue a tu navegador por defecto; cámbialo cuando quieras con el
  interruptor de sol y luna.
- 🌍 **6 idiomas.** English, Türkçe, Deutsch, Español, Français, Русский.

## Cómo funciona

1. Abre la página de un producto y haz clic derecho en el precio → **Seguir este precio**.
2. Haz clic en el elemento del precio para confirmarlo.
3. Fija un precio objetivo y cada cuánto comprobarlo. Guarda.
4. PriceWatch revisa la página según el horario y te avisa cuando el precio llega a tu objetivo.

La primera vez que sigues un producto en un sitio nuevo, Chrome te pide permiso para que
PriceWatch lea ese sitio. PriceWatch nunca pide acceso a todos los sitios a la vez.

## Capturas de pantalla

**Todos tus seguimientos de un vistazo**: precio actual, objetivo, variación y próxima comprobación.

![Lista de seguimientos](../../assets/screenshots/es/1-trackers.png)

**Historial de precios de cada producto**, aquí en modo oscuro.

![Detalle del producto con gráfico de precios](../../assets/screenshots/es/2-detail-dark.png)

**Añadir un producto**: haz clic derecho en el precio de la página y fija tu objetivo. La moneda y
el formato numérico se detectan por ti.

![Añadir seguimiento de precio](../../assets/screenshots/es/3-add-tracker.png)

**Ajustes**: idioma, sonido de notificación, Telegram, Gotify y webhooks.

![Ajustes](../../assets/screenshots/es/4-settings-dark.png)

<sub>Las capturas usan datos de ejemplo.</sub>

## Canales de notificación

| Canal | Qué necesitas |
|---|---|
| Notificación del navegador | Nada |
| Sonido | Nada (elige uno de los 9 sonidos en Ajustes) |
| Contador de la barra de herramientas | Nada. Siempre activo: cuenta las bajadas que no has visto y se reinicia al abrir PriceWatch |
| Telegram | Tu propio token de bot y ID de chat (de @BotFather) |
| Gotify | La URL de tu servidor Gotify y un token de aplicación |
| Webhook | Cualquier URL que acepte un POST en JSON. Los webhooks de Discord y Slack funcionan tal cual |

## Privacidad

PriceWatch no tiene cuentas de usuario, ni analíticas, ni anuncios, ni servidor propio. Solo se
conecta a las páginas de producto que decides seguir y, si los configuras, a tu propio bot de
Telegram, servidor Gotify o webhook. Tus productos, tu historial de precios y tus ajustes nunca
salen de tu navegador.

Lee la [Política de privacidad](PRIVACY.md) completa.

## Notas de versión

Consulta [CHANGELOG.md](../../CHANGELOG.md) (en inglés).

## Contacto

¿Preguntas, ideas o errores? Abre un issue en este repositorio.
