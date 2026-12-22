GIRL 3D AI — PROJECT ANDROID

Isi:
- Aplikasi Android wrapper berbasis WebView
- Game 3D dimuat dari assets/index.html
- Mode perintah lokal berjalan tanpa API key
- Koneksi GPT online membutuhkan backend Node.js yang di-hosting terpisah

PENTING:
Ini adalah project Android Studio, BUKAN APK yang sudah dikompilasi.
Untuk menghasilkan APK:
1. Install Android Studio versi stabil.
2. Buka folder Girl3DAI-Android.
3. Tunggu Gradle Sync selesai (perlu internet untuk mengunduh dependency).
4. Pilih Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK debug biasanya muncul di app/build/outputs/apk/debug/app-debug.apk.

Catatan teknis:
Halaman game memakai Three.js dari CDN, jadi koneksi internet dibutuhkan untuk memuat engine 3D.
Chat lokal tetap tersedia. Endpoint /api/command perlu backend Node.js online agar pemrosesan GPT aktif.
Jangan pernah menaruh OPENAI_API_KEY di aplikasi Android.
