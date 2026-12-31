# Foto-BB

Kamera web dengan panduan posisi kepala dan bahu, latar putih otomatis, dan unduhan foto profil. Seluruh foto diproses di browser.

- `index.html`: seluruh tampilan dan logika.
- `lib/`: ONNX Runtime Web 1.31.1 (MIT) dan MediaPipe Tasks Vision 0.10.35 (Apache 2.0).
- `models/modnet_photographic.onnx`: pemisah latar [MODNet](https://github.com/ZHKKKe/MODNet) (Apache 2.0), ekspor ONNX dari [yakhyo/modnet](https://github.com/yakhyo/modnet).
- `models/pose_landmarker_lite.task`: deteksi posisi MediaPipe (Apache 2.0).

Folder `lib/` dan `models/` harus ikut dipasang bersama `index.html`.

Untuk mencoba di komputer: `python3 -m http.server`, lalu buka `http://localhost:8000`.
