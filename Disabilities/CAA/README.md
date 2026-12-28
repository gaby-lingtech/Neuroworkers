# 🗣️ Mi Voz CAA | My Voice AAC

Aplicación web progresiva (**PWA**) de comunicación aumentativa y alternativa (CAA) dentro del ecosistema **Neuroworkers**. Está pensada para apoyar la expresión cotidiana, la autonomía laboral y el uso ágil en móvil y escritorio.

Progressive Web App (**PWA**) for Augmentative and Alternative Communication (AAC) within the **Neuroworkers** ecosystem, built to support everyday expression, workplace autonomy, and smooth use on mobile and desktop.

- 🌐 **URL en vivo / Live URL:** `https://gaby-lingtech.github.io/Neuroworkers/Disabilities/CAA/`
- 🌍 **Idioma / Language:** Español (ES) / English (EN)
- ⚖️ **Licencia / License:** Revisa `../LICENSE.md` o la licencia vigente de `Disabilities/` (CC BY-NC-SA 4.0 para uso no comercial; licencia comercial directa para usos comerciales).

---

## 🇪🇸 Español (ES)

### ✨ Características principales
- 🧩 **Interfaz PWA autocontenida:** Toda la aplicación vive en `index.html` sin depender de carpetas externas de scripts o estilos.
- 📲 **Instalable en pantalla de inicio:** Configurada con `manifest.json` e iconos `icon-192.png` y `icon-512.png`.
- 🖼️ **Vista previa en tiendas/instaladores:** Incluye `screenshot-desktop.png` y `screenshot-mobile.jpg` para la experiencia de instalación.
- 📴 **Soporte offline:** Gestionado mediante `sw.js` (Service Worker) tras la primera carga.
- 💾 **Persistencia con `localStorage`:** Los datos, frases y ajustes se guardan en `localStorage` dentro del navegador o de la app instalada, sin depender de servidores externos.
- ♿ **Enfoque neuroafirmativo:** Pensada para reducir fricción y facilitar el acceso sin suscripciones pagas.

### 🗂️ Archivos del proyecto
- `index.html` — Interfaz principal de la PWA.
- `manifest.json` — Metadatos, iconos y capturas de la aplicación.
- `sw.js` — Service Worker para caché y funcionamiento sin conexión.
- `icon-192.png` — Icono PWA de 192×192 px.
- `icon-512.png` — Icono PWA de 512×512 px.
- `screenshot-desktop.png` — Captura de referencia para escritorio.
- `screenshot-mobile.jpg` — Captura de referencia para móvil.

### 🚀 Cómo usarla e instalarla
1. Entra a `https://gaby-lingtech.github.io/Neuroworkers/Disabilities/CAA/`.
2. **Android / Chrome:** Abre el menú del navegador y elige *Instalar aplicación* o *Agregar a la pantalla principal*.
3. **iPhone / Safari:** Toca *Compartir* y luego *Agregar a inicio*.
4. **Pruebas locales:** Sirve la carpeta con un servidor estático local (por ejemplo, Live Server) para probar `manifest.json` y `sw.js`.

### 🔍 Indexación y privacidad
- Incluida en el `sitemap.xml` principal (`https://gaby-lingtech.github.io/sitemap.xml`).
- **Privacidad por diseño:** Al usar `localStorage`, la información permanece en el dispositivo y no se envía a servidores externos. Ten en cuenta que borrar los datos del navegador o cambiar de equipo puede limpiar lo guardado si no haces respaldo.

---

## 🇬🇧 English (EN)

### ✨ Key features
- 🧩 **Self-contained PWA:** The entire app lives in `index.html` with no extra script or stylesheet folders required.
- 📲 **Home-screen installable:** Configured via `manifest.json` with `icon-192.png` and `icon-512.png`.
- 🖼️ **Install previews:** Includes `screenshot-desktop.png` and `screenshot-mobile.jpg`.
- 📴 **Offline support:** Handled by `sw.js` (Service Worker) after the first visit.
- 💾 **`localStorage` persistence:** Phrases, data, and settings are stored in `localStorage` inside the browser or installed app, with no external server dependency.
- ♿ **Neuro-affirmative approach:** Designed for low-friction access without paid subscriptions.

### 🗂️ Project files
- `index.html` — Main PWA interface.
- `manifest.json` — App metadata, icons, and screenshots.
- `sw.js` — Service Worker for caching and offline use.
- `icon-192.png` — 192×192 px PWA icon.
- `icon-512.png` — 512×512 px PWA icon.
- `screenshot-desktop.png` — Desktop reference screenshot.
- `screenshot-mobile.jpg` — Mobile reference screenshot.

### 🚀 How to use and install
1. Open `https://gaby-lingtech.github.io/Neuroworkers/Disabilities/CAA/`.
2. **Android / Chrome:** Open the browser menu and select *Install app* or *Add to Home screen*.
3. **iPhone / Safari:** Tap *Share* and then *Add to Home Screen*.
4. **Local testing:** Serve the folder with a local static server (such as Live Server) so `manifest.json` and `sw.js` run properly.

### 🔍 Indexing and privacy
- Listed in the main `sitemap.xml` (`https://gaby-lingtech.github.io/sitemap.xml`).
- **Privacy by design:** Because `localStorage` keeps data on the device, no personal data is sent to external backends. Clearing browser data or switching devices can remove saved entries unless backed up.
