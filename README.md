# FIGO Miomas App — v2.0.3 (GitHub Pages)

Aplicación Web Progresiva (PWA) para la **clasificación ecográfica FIGO (0–8) de leiomiomas uterinos**, mapeo múltiple con cálculo automático de volumen, reporte clínico imprimible y envío rápido por WhatsApp.

## Archivos incluidos en este paquete

- `index.html` — Aplicación completa autónoma (HTML + CSS + JS).
- `manifest.json` — Configuración de instalación como app (Android, iOS, Windows, Mac).
- `sw.js` — Service Worker para funcionamiento offline y gestión de caché (`figo-miomas-v2.0.3`).
- `version.json` — Control de versión para detección automática de actualizaciones en GitHub Pages.
- `icon.svg` — Ícono vectorial adaptativo de la aplicación.
- `README.md` — Esta guía de despliegue y uso.

## Cómo subir a GitHub Pages

1. Descomprime `figo-miomas-app-github-v2.0.3.zip`.
2. Sube los 6 archivos a la raíz de tu repositorio en GitHub (por ejemplo: `main` / `/root`).
3. En **Settings → Pages**, selecciona la rama `main` y la carpeta `/ (root)` y guarda.
4. Abre la URL de tu sitio (`https://<tu-usuario>.github.io/<tu-repo>/`).

## Actualizaciones futuras

Cuando actualices la app en GitHub:
1. Cambia el valor de `"version"` en `version.json`.
2. Cambia `APP_VERSION` en `index.html` y `CACHE_NAME` en `sw.js` al mismo número de versión.
3. Los dispositivos mostrarán automáticamente el aviso de **Nueva versión disponible** con botón para actualizar.
