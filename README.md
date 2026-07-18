# VoiceApp — Landing

Landing page de **VoiceApp**, la app de dictado por voz para Windows (mantén `Ctrl` + `.`, habla, y el texto se escribe solo donde tengas el cursor).

Construida con [Astro](https://astro.build) + [Motion](https://motion.dev).

## 📥 Descargar VoiceApp

- **Enlace directo (última versión):**
  https://github.com/albertcharmelo/voiceapp-landing/releases/latest/download/VoiceApp-setup.exe
- Todas las versiones: [Releases](https://github.com/albertcharmelo/voiceapp-landing/releases)

### Instructivo de instalación (para cualquier persona 💙)

1. Haz clic en el enlace de descarga de arriba. Se guarda `VoiceApp-setup.exe` en tu carpeta **Descargas**.
2. Haz doble clic sobre `VoiceApp-setup.exe`.
3. Si aparece una ventana azul que dice **«Windows protegió su PC»**, es normal (la app es nueva y aún no está firmada): pulsa **Más información** → **Ejecutar de todas formas**.
4. Sigue los pasos del instalador (siguiente → siguiente → finalizar).
5. VoiceApp queda en la **bandeja del sistema** (junto al reloj). Para dictar: mantén `Ctrl` + `.`, habla en español, suelta la tecla y el texto aparece donde tengas el cursor.

## 🛠 Desarrollo local

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # genera el sitio estático en dist/
```

## 🚀 Despliegue en VPS

El sitio es 100 % estático: basta con servir la carpeta `dist/` con Nginx (o cualquier servidor web).

```bash
# En el VPS
git clone https://github.com/albertcharmelo/voiceapp-landing.git
cd voiceapp-landing
npm install
npm run build
```

Ejemplo de configuración de Nginx:

```nginx
server {
    listen 80;
    server_name tudominio.com;

    root /ruta/a/voiceapp-landing/dist;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

Para actualizar el sitio: `git pull && npm install && npm run build` y recarga Nginx si hace falta.

## 📦 Publicar una nueva versión de la app

1. Compila la app Tauri: `npm run tauri build` (en el repo de VoiceApp).
2. Renombra el instalador NSIS a `VoiceApp-setup.exe`.
3. Crea un release: `gh release create vX.Y.Z VoiceApp-setup.exe --title "VoiceApp X.Y.Z"`.

El botón de descarga de la landing apunta a `releases/latest/download/VoiceApp-setup.exe`, así que siempre servirá la última versión sin tocar el HTML.
