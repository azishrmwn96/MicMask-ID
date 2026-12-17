# MicMask-ID

MicMask versi **Bahasa Indonesia** — aplikasi Android pengubah suara AI real-time.

- Upstream: [Taocrypt/MicMask](https://github.com/Taocrypt/MicMask) oleh Taocrypt
- Lisensi: GPL-3.0 (sama seperti upstream, lihat `LICENSE`)
- Perubahan di fork ini: terjemahan antarmuka ke Bahasa Indonesia
  (`app/src/main/assets/i18n/id.json`, pilihan bahasa "Bahasa Indonesia",
  mengikuti bahasa sistem bila sistem berbahasa Indonesia) dan workflow
  build APK debug arm64.
- Catatan: aset biner (ikon, audio, zip) tidak disimpan di repo ini;
  workflow build memulihkannya dari repo upstream saat build.
