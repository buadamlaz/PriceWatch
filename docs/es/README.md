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
  <a href="https://chromewebstore.google.com/detail/pricewatch/neabiodpgpebbbjllfcecgjhenglaemb"><img src="../../assets/badges/chrome-web-store-es.png" width="238" alt="Disponible en Chrome Web Store"></a>
</p>

## ¿Qué es PriceWatch?

PriceWatch es una extensión de Chrome que vigila los precios de los productos por ti. Haz clic
derecho en un precio de cualquier tienda, indica cuánto estás dispuesto a pagar y PriceWatch
revisará la página en segundo plano. En cuanto el precio baje hasta tu objetivo, te enterarás al
momento.

Funciona en cualquier sitio, no solo en una lista fija de tiendas compatibles: tú señalas el
precio y PriceWatch recuerda dónde está.

## Lo más destacado

- 🎯 **Funciona en cualquier tienda online.** Clic derecho en un precio, elígelo y listo. Los precios divididos (como `100` y `,84` por separado) se reconocen solos.
- 📋 **Una lista que muestra qué ha cambiado.** Tarjetas de resumen (en seguimiento, bajadas en 24 horas, requieren atención), filtros, orden y un mini gráfico de precios en cada fila.
- 🧺 **Varios a la vez.** Selecciona productos para pausarlos, comprobarlos, moverlos o eliminarlos juntos, o arrastra un producto a una categoría.
- 📈 **Una página para cada producto.** Precio actual, mínimo y máximo, gráfico de 7 días, 30 días o todo, y un consejo de compra.
- 💰 **Objetivo en un clic.** El precio leído de la página se muestra grande; un clic fija el aviso un 5, 10, 15 o 20 % por debajo.
- ⏱️ **Tu horario.** Cada 15 minutos, cada pocas horas, una vez al día o el intervalo que quieras, por producto. Modo rápido y de página completa, elegido por ti.
- 🔔 **Avisos a tu manera.** Contador rojo en el icono, notificación del navegador, sonido (12 para elegir), tu propio bot de Telegram, Gotify o un webhook (Discord, Slack y otros).
- 💾 **Copia de seguridad y restauración.** Todos los seguimientos, historial, categorías y ajustes en un archivo JSON. Al cargarlo, reemplaza o combina.
- 🔒 **Privado por diseño.** Sin cuenta, sin analíticas, sin servidor propio. Tu lista se queda en tu navegador.
- 🌓 **Claro, oscuro o automático.** 🌍 **6 idiomas:** English, Türkçe, Deutsch, Español, Français, Русский.

## Cómo funciona

1. Abre la página de un producto y haz clic derecho en el precio → **Seguir este precio**.
2. Haz clic en el elemento del precio para confirmarlo.
3. Fija un precio objetivo y cada cuánto comprobarlo. Guarda.
4. PriceWatch revisa la página según el horario y te avisa cuando el precio llega a tu objetivo.

La primera vez que sigues un producto en un sitio nuevo, Chrome te pide permiso para que
PriceWatch lea ese sitio. PriceWatch nunca pide acceso a todos los sitios a la vez.

## Capturas de pantalla

**Lista de seguimiento**: precio, último cambio y mini gráfico de cada producto; filtra, ordena y selecciona varios.

<table>
  <tr>
    <th width="50%">Claro</th>
    <th width="50%">Oscuro</th>
  </tr>
  <tr>
    <td><img src="../../assets/screenshots/es/1-trackers.png" alt="Lista de seguimiento (Claro)"></td>
    <td><img src="../../assets/screenshots/es/1-trackers-dark.png" alt="Lista de seguimiento (Oscuro)"></td>
  </tr>
</table>

**Página del producto**: gráfico de precios, mínimo y máximo, ajustes y consejo de compra.

<table>
  <tr>
    <th width="50%">Claro</th>
    <th width="50%">Oscuro</th>
  </tr>
  <tr>
    <td><img src="../../assets/screenshots/es/2-detail.png" alt="Página del producto (Claro)"></td>
    <td><img src="../../assets/screenshots/es/2-detail-dark.png" alt="Página del producto (Oscuro)"></td>
  </tr>
</table>

**Añadir un producto**: el precio leído, objetivos rápidos, frecuencia y avisos en una sola pantalla.

<table>
  <tr>
    <th width="50%">Claro</th>
    <th width="50%">Oscuro</th>
  </tr>
  <tr>
    <td><img src="../../assets/screenshots/es/3-add-tracker.png" alt="Añadir seguimiento (Claro)"></td>
    <td><img src="../../assets/screenshots/es/3-add-tracker-dark.png" alt="Añadir seguimiento (Oscuro)"></td>
  </tr>
</table>

**Ajustes**: idioma, sonido, canales predeterminados, copia de seguridad, Telegram, Gotify y webhooks.

<table>
  <tr>
    <th width="50%">Claro</th>
    <th width="50%">Oscuro</th>
  </tr>
  <tr>
    <td><img src="../../assets/screenshots/es/4-settings.png" alt="Ajustes (Claro)"></td>
    <td><img src="../../assets/screenshots/es/4-settings-dark.png" alt="Ajustes (Oscuro)"></td>
  </tr>
</table>

<sub>Las capturas usan datos de ejemplo.</sub>

## Canales de notificación

| Canal | Qué necesitas |
|---|---|
| Notificación del navegador | Nada |
| Sonido | Nada (elige uno de los 12 sonidos en Ajustes) |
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
