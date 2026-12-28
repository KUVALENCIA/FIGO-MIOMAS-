# FIGO Miomas App — v2.0.7 (GitHub Pages)

Aplicación Web Progresiva (PWA) para la **clasificación ecográfica FIGO (0–8) de leiomiomas uterinos**, mapeo múltiple con cálculo automático de volumen, reporte clínico imprimible y envío rápido por WhatsApp.

## Novedades en v2.0.7
- **Actualización PWA corregida**: se reemplazó `location.reload(true)` (ignorado por navegadores modernos) por la función `forceAppUpdate()`, que borra la caché del navegador (`caches.delete`), desregistra el Service Worker antiguo y fuerza la recarga con la nueva versión.
- **Estrategia `network-first` en `sw.js`**: tanto `version.json` como `index.html` ahora se solicitan primero a la red cuando hay internet, evitando que la app se quede atrapada en una versión vieja en caché.

## Archivos incluidos en este paquete
- `index.html` — Aplicación completa autónoma (HTML + CSS + JS).
- `manifest.json` — Configuración de instalación como app (Android, iOS, Windows, Mac).
- `sw.js` — Service Worker para funcionamiento offline y gestión de caché (`figo-miomas-v2.0.7`).
- `version.json` — Control de versión para detección automática de actualizaciones en GitHub Pages.
- `icon.svg` — Ícono vectorial adaptativo de la aplicación.
- `README.md` — Esta guía de despliegue y uso.

## Cómo subir a GitHub Pages
1. Descomprime `figo-miomas-app-github-v2.0.7.zip`.
2. Sube los 6 archivos a la raíz de tu repositorio en GitHub (`main` / `/root`).
3. En **Settings → Pages**, selecciona la rama `main` y la carpeta `/ (root)` y guarda.
4. Abre la URL de tu sitio (`https://<tu-usuario>.github.io/<tu-repo>/`).
