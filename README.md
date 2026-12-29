# Un Lugar Seguro v22 — Paquete PWA y Base Nativa (Android + iOS)

Este paquete convierte tu `un-lugar-seguro-v22.html` en una **PWA instalable** adaptada a:
- **Nubia Z70 Ultra** (Android)
- **Samsung Tab S9 Ultra** (Android tablet, diseño adaptable hasta 960px)
- **iPhone / iPad** (Safari -> Compartir -> Añadir a pantalla de inicio)

## 1. Uso inmediato (PWA)
Sube los archivos de `www/` a cualquier hosting HTTPS estático (GitHub Pages, Cloudflare Pages, Netlify o Vercel):
- `www/index.html`
- `www/manifest.webmanifest`
- `www/sw.js`
- `www/icons/icon-192.png`
- `www/icons/icon-512.png`

## 2. Compilar APK / AAB (Android) o proyecto Xcode (iOS) con Capacitor
```bash
npm init -y
npm install @capacitor/core @capacitor/cli @capacitor/android @capacitor/ios
npx cap init "Un Lugar Seguro" "com.lugarseguro.v22" --web-dir www
npx cap add android
npx cap add ios
npx cap sync
```
- En **Android Studio**: abre `android/` y genera el APK o AAB firmado.
- En **macOS + Xcode**: abre `ios/App/App.xcworkspace` (requiere cuenta Apple Developer para firmar/publicar en App Store).
