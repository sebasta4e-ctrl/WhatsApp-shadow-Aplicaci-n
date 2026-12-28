# WHATSAPP SHADOW — Azul eléctrico

Paquete inicial PWA para alojar en GitHub Pages.

## Publicar
1. Descomprime el ZIP.
2. Sube `index.html`, `manifest.webmanifest` y `sw.js` a la raíz del repositorio.
3. En GitHub abre Settings → Pages.
4. En Build and deployment selecciona Deploy from a branch, rama `main`, carpeta `/ (root)`, y guarda.
5. Abre la URL de GitHub Pages en Chrome Android → menú ⋮ → Instalar aplicación / Añadir a pantalla principal.

## Limitaciones importantes
Esta entrega es una PWA de demostración, no un APK Android. No implementa cifrado real, autenticación biométrica, almacenamiento seguro persistente ni bloqueo automático fiable. Los registros y fotos viven solo en memoria de la página. No guardes información sensible.
La app es independiente: no accede, importa ni oculta los mensajes o contactos de WhatsApp.
