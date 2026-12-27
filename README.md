# FIGO Miomas App — v2.0.4 (GitHub Pages)

Aplicación Web Progresiva (PWA) para la **clasificación ecográfica FIGO (0–8) de leiomiomas uterinos**, mapeo múltiple con cálculo automático de volumen, reporte clínico imprimible y envío rápido por WhatsApp.

## Novedades en v2.0.4
- **Selección interactiva en el esquema SVG**: ahora puedes hacer clic o tocar directamente cualquier marcador FIGO (`0`, `1`, `2`, `2-5`, `3`, `4`, `5`, `6`, `7`, `8`) en la imagen para seleccionarlo, con resaltado visual sincronizado con los botones.
- **Observaciones duales (Selección + Texto libre)**: se agregó un menú desplegable con hallazgos frecuentes (degeneración hialina, quística, calcificaciones, necrosis, etc.) que se combina automáticamente con el campo de texto libre para observaciones personalizadas.

## Archivos incluidos en este paquete
- `index.html` — Aplicación completa autónoma (HTML + CSS + JS).
- `manifest.json` — Configuración de instalación como app (Android, iOS, Windows, Mac).
- `sw.js` — Service Worker para funcionamiento offline y gestión de caché (`figo-miomas-v2.0.4`).
- `version.json` — Control de versión para detección automática de actualizaciones en GitHub Pages.
- `icon.svg` — Ícono vectorial adaptativo de la aplicación.
- `README.md` — Esta guía de despliegue y uso.

## Cómo subir a GitHub Pages
1. Descomprime `figo-miomas-app-github-v2.0.4.zip`.
2. Sube los 6 archivos a la raíz de tu repositorio en GitHub (`main` / `/root`).
3. En **Settings → Pages**, selecciona la rama `main` y la carpeta `/ (root)` y guarda.
4. Abre la URL de tu sitio (`https://<tu-usuario>.github.io/<tu-repo>/`).
