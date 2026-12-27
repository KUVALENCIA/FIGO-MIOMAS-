# FIGO Miomas - App Web (PWA)

Aplicación web responsiva para la clasificación FIGO de miomas uterinos y generación de reportes de ultrasonido en **Android, iOS, Windows y Mac**.

## Características
- **Diagrama interactivo SVG** de la clasificación FIGO (0 al 8 e híbrido 2-5).
- **Cálculo automático de volumen uterino** y de cada mioma en cm³.
- **Logo y datos de clínica personalizables**, guardados localmente en cada dispositivo (`localStorage`).
- **Hoja membretada para impresión / PDF** y botón para **WhatsApp**.
- **Actualización automática en GitHub Pages** mediante `version.json` y `sw.js`.

## Cómo subir a GitHub Pages
1. Crea un repositorio público en GitHub (ej. `figo-miomas`).
2. Sube **todos** los archivos de esta carpeta (`index.html`, `manifest.json`, `sw.js`, `version.json`, `icon.svg`).
3. Ve a **Settings → Pages → Branch: main → Save**.
4. Abre la URL generada en tu Android, iOS, Windows o Mac e instálala desde el navegador (**Agregar a pantalla de inicio** / **Instalar app**).

## Cómo publicar una actualización
1. Edita `APP_VERSION` en `index.html` (ej. `"2.0.1"`).
2. Edita `"version"` en `version.json` al mismo número (`"2.0.1"`).
3. Actualiza `CACHE_NAME` en `sw.js` (ej. `'figo-miomas-v2.0.1'`).
4. Sube los cambios a GitHub. Los dispositivos mostrarán un aviso automático para actualizar.
