# CLAUDE.md — wms-scanner

Este repo es el **escáner de códigos de barras** de Ulax WMS, publicado por GitHub Pages y consumido desde la web app de Google Apps Script (`Scanner.gs`).

- **URL publicada**: `https://pascualinidavid-cell.github.io/wms-scanner/scanner.html`
- Es una página HTML estática, sin build ni dependencias — no hay `package.json`, Node ni npm involucrados.

## Cómo funciona

`scanner.html` usa la **BarcodeDetector API nativa del navegador** (`window.BarcodeDetector`), no QuaggaJS. Si el navegador no la soporta, muestra un mensaje de error y sugiere actualizar Chrome o cargar el código a mano.

Formatos pedidos (filtrados contra `BarcodeDetector.getSupportedFormats()` cuando está disponible): `itf`, `ean_13`, `ean_8`, `upc_a`, `upc_e`, `code_128`, `code_39`, `code_93`, `codabar`, `data_matrix`, `qr_code`.

## Parámetros de URL

- `volver` — URL codificada a la que volver una vez escaneado, se le agrega `&barcode=<código leído>`
- `auto=1` — modo automático: vuelve solo al detectar, sin pedir confirmación (usado en pantallas de Buscar y Mover)

## Notas

- Al detectar un código: vibra el celular (si soporta `navigator.vibrate`) y reproduce un doble beep sintetizado con `AudioContext`.
- El diagnóstico en pantalla (`#diag`) muestra formatos activos, resolución de cámara, intentos y errores — útil para debug en el celular sin devtools.
- Sin lógica de servidor: todo el estado vive en el DOM/JS de la página.
