# Front Alertas

App web instalable para que los usuarios de Front reciban las alertas de compra y venta como notificaciones en el celular (Android y iPhone).

## Cómo mandar una alerta

1. Entrá a [onesignal.com](https://onesignal.com) y abrí la app **Front Alertas**.
2. Andá a **Messages › Push › New Push**.
3. Elegí el público: **Subscribed Users** (todos) o un segmento.
4. Escribí:
   - **Título:** corto y claro. Ejemplo: `🟢 Compramos Palo Alto Networks`
   - **Mensaje:** el detalle. Ejemplo: `Sumamos PANW a la Cartera Plus. Te mandamos el comunicado por mail.`
   - **Launch URL** (opcional): un link, por ejemplo al comunicado o a front.exchange.
5. Tocá **Review and Send**. Si querés, programalo para otro horario en **Schedule**.

## Configuración (una sola vez)

1. En OneSignal, creá una app de tipo **Web** con:
   - **Site URL:** `https://macalan10.github.io`
   - **Default icon:** `https://macalan10.github.io/front-alertas/icons/icon-192.png`
2. Copiá el **App ID** (Settings › Keys & IDs) y pegalo en `config.js`.

## Archivos

- `index.html`: la app.
- `config.js`: el App ID de OneSignal.
- `OneSignalSDKWorker.js`: el service worker que recibe las notificaciones.
- `manifest.webmanifest` e `icons/`: para instalarla como app.
