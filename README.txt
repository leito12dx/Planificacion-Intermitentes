# PF Hockey - Calculadora VIFT

## Contenido
- `index.html`: aplicación web.
- `manifest.webmanifest`: configuración instalable.
- `sw.js`: caché para uso offline después de la primera carga.
- `icon.svg`: icono de la aplicación.

## Probar en computadora
Abrí `index.html` en un navegador. La calculadora, la tabla y el registro local funcionan. Para instalarla como PWA y habilitar el service worker/offline, publicala mediante HTTPS (por ejemplo GitHub Pages o Netlify).

## Publicar gratis con GitHub Pages
1. Iniciá sesión en GitHub y creá un repositorio nuevo, por ejemplo `pf-hockey-vift`.
2. Subí los cuatro archivos (`index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`) a la raíz.
3. En el repositorio, entrá a Settings > Pages.
4. En Build and deployment elegí Deploy from a branch, seleccioná `main` y `/root`, y guardá.
5. GitHub te dará una URL. Abrila desde el celular y elegí “Agregar a pantalla de inicio” o “Instalar aplicación”.

## Datos
La primera versión guarda el plantel en el almacenamiento local del navegador. Exportá CSV periódicamente como respaldo. No sincroniza datos entre dispositivos ni incluye autenticación.
