# Buckshot Clone — Android

APK wrapper native untuk game **Buckshot Clone 3D** (fan-made, bukan game asli).
WebView fullscreen memuat seluruh game dari `app/src/main/assets/www/` —
100% offline (Three.js di-bundle lokal di `www/three/`).

- Package: `com.febian13.buckshot` (minSdk 24 / Android 7.0, targetSdk 34)
- Ikon: peluru live merah + shotgun (res/mipmap-xxhdpi/ic_launcher.png)
- Landscape + immersive fullscreen, layar tetap nyala saat main
- Izin: hanya INTERNET (tidak dipakai saat normal karena semua asset lokal)

## Build

```bash
gradle -p buckshot-android assembleDebug
# hasil: buckshot-android/app/build/outputs/apk/debug/app-debug.apk
```

Atau otomatis: workflow `.github/workflows/build-apk.yml` membuild APK di
setiap push dan mengunggahnya sebagai artifact `BuckshotClone-APK`.

## Update game di dalam APK

Setelah mengubah `index.html` (folder `www/`), sinkronkan dari sumber game:

```bash
cp index.html buckshot-android/app/src/main/assets/www/index.html
```

lalu build ulang. APK siap pakai tersedia di `apk/BuckshotClone-v1.0.apk`.
