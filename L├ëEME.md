# Calistenia — PWA instalable

App de calistenia para principiantes: entrenamientos guiados de ~30 min en casa,
con registro diario, progreso, récords, logros e infografía de cada ejercicio.
Funciona **sin conexión** y se **instala** en el móvil como una app más.

## Contenido
- `index.html` — punto de entrada.
- `app.js` — la aplicación completa (React, ya compilada; no necesita build).
- `manifest.webmanifest` — metadatos de instalación.
- `sw.js` — service worker (caché para uso offline).
- `icon-*.png`, `apple-touch-icon.png`, `favicon-64.png` — iconos.

## Probarla en tu ordenador
Hay que servirla por HTTP (el service worker y el manifiesto **no** funcionan con `file://`).
Desde esta carpeta, cualquiera de estas:

```bash
npx serve .
# o
python3 -m http.server 8000
```

Abre la URL que te indique (p. ej. http://localhost:8000). En `localhost` la instalación
y el offline funcionan aunque no haya HTTPS.

## Instalarla en el móvil
1. Publica esta carpeta en cualquier hosting estático con **HTTPS** (Netlify, Vercel,
   GitHub Pages, Cloudflare Pages, tu propio servidor…). El requisito es servir los
   archivos tal cual, en la raíz del sitio.
2. Abre la URL en el móvil:
   - **Android (Chrome)**: menú ⋮ → "Añadir a pantalla de inicio" / "Instalar app".
   - **iOS (Safari)**: Compartir → "Añadir a pantalla de inicio".
3. Se instalará con su icono y se abrirá a pantalla completa.

> Truco para probar rápido desde el móvil sin publicar: sirve en local y expón el puerto
> con un túnel (p. ej. `cloudflared tunnel --url http://localhost:8000`), que te da una URL HTTPS temporal.

## Datos
Todo (sesiones, racha, récords, peso, ajustes) se guarda en `localStorage`, **en el
dispositivo y navegador** donde uses la app. No se envía nada a ningún servidor.

## Notas técnicas
- Compilada con esbuild en un único `app.js` autocontenido (incluye React y recharts),
  por lo que funciona offline sin depender de CDNs.
- Las tipografías se cargan de Google Fonts cuando hay conexión; sin ella, usa las del sistema.
