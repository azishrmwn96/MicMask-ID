# MicMask-ID

**Aplikasi Android pengubah suara AI real-time yang benar-benar native — versi Bahasa Indonesia**

Bahasa Indonesia | [English](README.en.md) | [中文 (upstream)](https://github.com/Taocrypt/MicMask)

![MicMask](docs/screenshots/banner.png)

[![Rilis](https://img.shields.io/github/v/release/azishrmwn96/MicMask-ID?label=rilis)](https://github.com/azishrmwn96/MicMask-ID/releases)
[![Lisensi](https://img.shields.io/github/license/azishrmwn96/MicMask-ID)](LICENSE)
[![Stars](https://img.shields.io/github/stars/azishrmwn96/MicMask-ID?style=flat)](https://github.com/azishrmwn96/MicMask-ID/stargazers)

MicMask mengubah suaramu menjadi suara lain secara real-time, langsung di HP, lalu memasukkannya ke mikrofon aplikasi lain — misalnya voice chat game, WhatsApp/Telegram call, Discord, atau live streaming. Lawan bicara mendengar suara yang sudah berubah, bukan suara aslimu.

> **Tentang fork ini:** MicMask-ID adalah fork Bahasa Indonesia dari [Taocrypt/MicMask](https://github.com/Taocrypt/MicMask) karya **Taocrypt**. Perubahan di fork ini: terjemahan antarmuka ke Bahasa Indonesia (`app/src/main/assets/i18n/id.json`, pilihan bahasa "Bahasa Indonesia", otomatis aktif bila bahasa sistem Indonesia), README Bahasa Indonesia ini, dan workflow build APK debug arm64. Lisensi tetap **GPL-3.0**, sama seperti upstream. Catatan: aset biner (ikon, audio, zip) tidak disimpan di repo ini; workflow build memulihkannya dari repo upstream saat build. Bila ada perbedaan isi dengan README upstream, versi upstream yang berlaku.

## Kenapa MicMask

- **Tanpa root**: menyuntikkan suara ke mikrofon sebagai user `shell` lewat [Shizuku](https://shizuku.rikka.app/), jadi HP biasa pun bisa.
- **Tanpa virtual machine, tanpa cloning aplikasi**: aplikasi target terpasang dan dibuka seperti biasa — tidak perlu dijalankan di dalam VM atau kontainer dual-app.
- **Inferensi AI sungguhan di perangkat**: konversi suara RVC berjalan di CPU HP dengan ONNX Runtime; rekamanmu tidak pernah meninggalkan perangkat.
- **Latensi rendah**: sekitar 300 ms end-to-end (diukur di Snapdragon 8 Gen 3, tier Standard).
- **Gratis dan open source**: GPL-3.0, tanpa langganan, tanpa pembelian dalam aplikasi.

## Fitur

- **Pengubah suara AI real-time**: tier Standard 0,3 detik / hemat daya 0,5 detik, pemilihan tier otomatis lewat benchmark dan turun otomatis bila HP tidak sanggup; pitch shift, index rate, silence gate, jumlah thread, pinning inferensi ke big core, dan lainnya bisa diatur; ganti suara saat sedang berjalan
- **Akselerasi inferensi (sejak beta 2.1)**: vocoder di ORT / NEON fp16 / NPU Snapdragon, HuBERT opsional di NPU; runtime NPU diunduh dari repository Maven resmi dengan persetujuanmu saat pertama dipakai dan tidak dibundel di APK
- **Benchmark sekali tap**: mengukur HP-mu lalu otomatis memilih vocoder, backend HuBERT, dan jumlah thread fitur/sintesis tercepat
- **Penyetelan suara (eksperimental)**: loudness follow (volume mengikuti suaramu sendiri), formant shift (lebih tebal/tipis tanpa mengubah pitch), phase lock (mengurangi klik halus di batas blok)
- **Impor suara**: unduh sekali tap dari repository model komunitas; impor RVC `.pth` + `.index` langsung di HP (dikonversi dan dikuantisasi di perangkat); kompatibel dengan ONNX hasil ekspor w-okada
- **Scope**: otomatis mendeteksi aplikasi yang sedang merekam, atau menargetkan aplikasi pilihanmu
- **Pengubah suara dasar**: pitch shifting latensi rendah plus efek suara, dengan preset bawaan (pria→wanita, loli, wanita dewasa, om-om, robot, …); preset custom bisa dibagikan dengan kode berbagi
- **Virtual sound card**: preset adegan, ruang, dinamika, EQ, dan efek lainnya
- **Efek suara ke mic**: efek suara CC0 bawaan; buat, impor, dan bagikan paket suara `.mim3`
- **Pengubah suara file**: konversi berkualitas tinggi untuk file audio utuh, audio panjang dipotong otomatis, ekspor atau kirim ke mic
- **Text to speech**: sintesis suara Bahasa Mandarin di perangkat berbasis GPT-SoVITS (belum mendukung Bahasa Indonesia)
- **Floating window**: ganti mode dan preset serta cek performa dari dalam game atau chat
- **Mode Normal**: tanpa Shizuku, beralih ke pengubah suara rekam-lalu-putar lewat speaker
- **Update dalam aplikasi**: update dari GitHub Releases, dengan mirror unduhan otomatis di Tiongkok daratan
- **Panduan pengguna**: di aplikasi pada "Pengaturan → Lainnya → Panduan pengguna", diambil online sehingga selalu terbaru

## Tangkapan layar

<p align="center">
<img src="docs/screenshots/store/01.png" width="30%"> <img src="docs/screenshots/store/02.png" width="30%"> <img src="docs/screenshots/store/03.png" width="30%">
<img src="docs/screenshots/store/04.png" width="30%"> <img src="docs/screenshots/store/05.png" width="30%"> <img src="docs/screenshots/store/06.png" width="30%">
</p>

Gambar promosi dibuat oleh [NimoteShot](https://github.com/mobiledevloperlab/nimoteshot) dari tangkapan layar perangkat asli (`docs/screenshots/01–06.png`).

## Unduh

APK versi Bahasa Indonesia: ambil `micmask-id-debug.apk` dari [GitHub Releases repo ini](https://github.com/azishrmwn96/MicMask-ID/releases/tag/id-latest). Versi upstream (Mandarin/Inggris): `MicMask-<versi>-android-arm64-v8a.apk` dari [rilis Taocrypt/MicMask](https://github.com/Taocrypt/MicMask/releases/latest). Bila MicMask sudah terpasang, upgrade di aplikasi lewat "Pengaturan → Lainnya → Tentang MicMask → Cek update".

## Mulai cepat

1. **Pasang MicMask**, baca dan setujui pemberitahuan penggunaan saat pertama dibuka, lalu izinkan izin mikrofon.
2. **Pasang dan jalankan Shizuku** (di Android 11+ bisa dijalankan dengan Wireless debugging — tanpa komputer atau root), lalu di MicMask pilih "Pengaturan → Mode jalan → Mode Shizuku" dan beri akses.
3. **Ambil suara**: tambahkan repository yang kamu percaya di "Pengaturan → Repository model" lalu unduh suara, atau tap "Impor model" di "Suara → Suara AI" untuk mengimpor `.pth` + `.index`.
4. **Mulai**: pilih suara, atur pitch shift (pria → wanita +12), tap "Mulai".
5. **Buka game / aplikasi chat-mu** dan bicara seperti biasa. Pakai headphone dan nyalakan "Live Monitor" untuk mendengar suara ubahanmu.

Langkah rinci, penjelasan parameter, dan pemecahan masalah ada di **[panduan pengguna](docs/manual.md)** (Bahasa Mandarin).

## Syarat

| Item | Syarat |
| --- | --- |
| Android | 8.0 atau lebih baru; mode injeksi Shizuku butuh Android 10 atau lebih baru |
| Arsitektur | arm64-v8a saja |
| Prosesor | Teruji di Snapdragon 8 Gen 3 dan Dimensity 9400 / 9500; di chip kelas menengah pakai tier hemat daya 0,5 detik; akselerasi NPU tersedia di Snapdragon dan Dimensity |
| Lainnya | Injeksi real-time butuh Shizuku; headphone disarankan |

## Keterbatasan yang diketahui

- Angka ±300 ms end-to-end diukur di Snapdragon 8 Gen 3 tier Standard; dengan NPU menyala, Dimensity 9400 / 9500 sekelas Snapdragon 8 Gen 3 (latensi status dalam aplikasi sekitar 610–690 ms, lihat bagian NPU). HP lain bisa lebih lambat, dan aplikasi turun ke tier hemat daya otomatis bila performa tidak cukup.
- Model terkuantisasi kehilangan sebagian kualitas dibanding versi desktop.
- Memakai speaker bisa menyebabkan howling; pakailah headphone.
- Di sebagian HP, kebijakan audio sistem tidak mengizinkan injeksi, sehingga pengubah suara real-time tidak tersedia (pakai Mode Normal rekam-lalu-putar sebagai gantinya).
- Mode Normal memutar lewat speaker, jadi lawan bicara mungkin ikut mendengar suara aslimu.
- Shizuku yang dijalankan lewat Wireless debugging harus dijalankan lagi setelah HP reboot.

Selengkapnya di bagian [FAQ dan pemecahan masalah](docs/manual.md#常见问题与排查) pada panduan.

## Model suara

MicMask **tidak membawa model suara apa pun**. Masukkan alamat repository di "Pengaturan → Repository model" (tautan models.json, atau repository GitHub/CNB), atau impor model lokal di halaman Suara AI. Hanya pakai suaramu sendiri atau model yang kamu berizin memakainya.

## NPU dan akselerasi inferensi

Sejak beta 2.1, pengubah suara AI real-time bisa mengalihkan sebagian inferensi ke NPU Snapdragon (QNN HTP):

- **Vocoder**: Auto / ORT / NEON fp16 / NPU. Auto mengukur pilihan-pilihannya dan mengambil yang tercepat; NEON fp16 butuh instruksi half-precision ARMv8.2.
- **HuBERT di NPU**: sakelar terpisah; saat pertama dipakai model ditulis ulang dan dikompilasi di perangkat, dan tetap di CPU bila tidak lebih cepat atau gagal verifikasi.
- **Komponen NPU**: runtime Qualcomm QNN dirilis dengan lisensi Qualcomm sendiri, bukan bagian dari kode open-source MicMask dan tidak didistribusikan di APK atau repository; saat pertama diaktifkan, dengan persetujuanmu, paket resminya diunduh dari Maven Central atau mirror-nya di Tiongkok daratan dan diverifikasi satu per satu.
- Platform Snapdragon yang didukung dicocokkan ke versi HTP-nya (V68–V81) berdasarkan SoC.
- Dimensity (Android 12 atau lebih baru, dalam pengujian): vocoder, HuBERT, dan pitch (RMVPE) bisa berjalan di NPU Dimensity (lewat Google LiteRT di NPU MediaTek). Dengan semuanya menyala, latensi status dalam aplikasi terukur 688 ms foreground / 666 ms background di OnePlus (Dimensity 9400, MT6991) dan 682 ms / 668 ms di Xiaomi (Dimensity 9500, MT6993), setara vivo X100 (Snapdragon 8 Gen 3) di 610–646 ms / 618–637 ms; sebelum NPU, dua HP Dimensity itu terukur 827–986 ms dan 857 ms di foreground. Jalur NPU belum diukur di Dimensity 9300 ke bawah; NNAPI dan WebGPU terukur lebih lambat dari CPU di keluarga Dimensity 9300, jadi tidak dipakai. Chip lain hanya memakai CPU.
- Bila ada error atau verifikasi gagal, aplikasi otomatis kembali ke jalur CPU, jadi audio tetap berjalan.

Pengukuran per perangkat, log, dan skrip konversi ada di [testapps/perftest/results](testapps/perftest/results/README.md). Angka latensi: sekitar 300 ms end-to-end di Snapdragon 8 Gen 3 tier Standard; latensi status dalam aplikasi sekitar 610–690 ms di Snapdragon 8 Gen 3 maupun Dimensity 9400 / 9500 (NPU menyala). Untuk HP lain, percayai benchmark-mu sendiri.

## Build dari kode sumber

```sh
./gradlew :app:assembleDebug
```

Butuh JDK 17 dan Android SDK (compileSdk 37). Penandatanganan rilis diberikan lewat `-PsigningProps=signing.properties` (storeFile / storePassword / keyAlias / keyPassword); jangan pernah commit file penandatanganan.

Push tag `v<versi>` membuat GitHub Actions membangun dan menerbitkan Release, dengan catatan dari [CHANGELOG.md](CHANGELOG.md). Panduan pengguna dalam aplikasi dibuat dari `docs/manual.md` saat build, jadi hanya file itu yang perlu dirawat.

Di fork ini, workflow `.github/workflows/build-id.yml` membangun APK debug arm64 versi Bahasa Indonesia dan menerbitkannya ke Release `id-latest`.

## Dukungan dan komunitas

- **Sponsor**: MicMask sepenuhnya gratis dan open source. Bila kamu menyukainya, kamu bisa mendukungnya di [Afdian](https://afdian.com/a/taocrypt); sponsor tampil di dinding sponsor dalam aplikasi, dan aplikasi tidak menampilkan promosi selama masa sponsor.
- **Grup QQ**: 780988679
- **Masukan**: [GitHub Issues upstream](https://github.com/Taocrypt/MicMask/issues), atau di aplikasi pada "Tentang MicMask → Komunitas & masukan → Laporkan masalah" (log bisa dilampirkan). Untuk masalah khusus terjemahan Bahasa Indonesia, buka issue di [repo ini](https://github.com/azishrmwn96/MicMask-ID/issues).

## Ucapan terima kasih

Dikelompokkan berdasarkan fungsi, yang terpenting lebih dulu di tiap kelompok (sama seperti "Tentang → Referensi" di aplikasi).

**Pengubah suara real-time**
- [RVC WebUI](https://github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI): Retrieval-based Voice Conversion
- [atri-vc](https://github.com/spider996/atri-vc): tempat proyek ini bermula — implementasi RVC real-time untuk Android
- [mobile-rvc](https://github.com/nasuiyile/mobile-rvc): referensi pengubah suara real-time di HP; kernel vocoder NEON fp16 native diporting dari proyek ini, dan parameter loudness follow, formant shift, serta phase lock juga mengikuti implementasinya (MIT, lihat NOTICE.md)
- [RVC-Android](https://github.com/ouor/RVC-Android): referensi inferensi RVC di Android

**Pengubah suara voiceprint**
- [MeanVC2](https://github.com/ASLP-lab/MeanVC2): mesin voiceprint eksperimental, konversi suara streaming zero-shot (ASLP-lab, kode dan bobot Apache-2.0), model diunduh sesuai kebutuhan
- [MeanVC2-ONNX](https://github.com/kiarina/meanvc2_onnx): ekspor ONNX dari MeanVC2 (kiarina, Apache-2.0); inferensi streaming MeanVC2 dan ekstraksi voiceprint MicMask diporting baris demi baris dari meanvc2_onnx-nya
- [Vocos](https://github.com/gemelo-ai/vocos): vocoder yang dipakai MeanVC2 (Copyright (c) 2023 Charactr Inc., MIT)
- [WavLM](https://github.com/microsoft/unilm/tree/master/wavlm): model representasi ucapan WavLM-Large yang dipakai encoder pembicara (Copyright (c) Microsoft Corporation, MIT)
- [Encoder pembicara (UniSpeech)](https://github.com/microsoft/UniSpeech/tree/main/downstreams/speaker_verification): model verifikasi pembicara WavLM-Large + ECAPA-TDNN untuk mengekstrak suara (Microsoft, CC BY-SA 3.0; diekspor ke ONNX dan dikuantisasi int8 oleh kiarina), diunduh sesuai kebutuhan, tidak dibawa di APK

**Text to speech**
- [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS): text to speech

**Ekstraksi pitch dan pemrosesan suara**
- [FCPE](https://github.com/CNChTu/FCPE): model ekstraksi pitch cepat opsional (MIT), dikonversi ke ONNX dan dikuantisasi oleh MicMask, diunduh sesuai kebutuhan
- [Alkove](https://github.com/alkove-ai/alkove): fokus suara opsional (ekstraksi pembicara target di perangkat, Apache-2.0); library native dibawa di APK, model diunduh sesuai kebutuhan

**Runtime inferensi**
- [LiteRT](https://github.com/google-ai-edge/LiteRT): mesin inferensi di perangkat dari Google (Apache-2.0); vocoder NPU Dimensity (dalam pengujian) memakainya untuk berjalan di NPU MediaTek
- [ONNX Runtime](https://github.com/microsoft/onnxruntime): mesin inferensi di perangkat

**Izin sistem dan injeksi**
- [Shizuku](https://github.com/RikkaApps/Shizuku): izin shell tanpa root

**Komponen UI**
- [Haze](https://github.com/chrisbanes/haze): blur latar untuk bar kaca lembut, top bar blur, dan panel dropdown (Apache-2.0)
- [Miuix](https://github.com/compose-miuix-ui/miuix): library komponen UI; sudut kelengkungan kontinu memakai miuix-squircle-nya (Apache-2.0)
- [NetPilot](https://github.com/katiusu/NetPilot): referensi desain untuk top bar blur, tombol kembali kaca, bottom bar kaca lembut, rail layar lebar, dropdown, animasi tombol pegas, dan mematikan blur saat hemat baterai (Apache-2.0, sebagian parameter disesuaikan; lihat NOTICE.md)

Pemberitahuan upstream dan pihak ketiga ada di [NOTICE.md](NOTICE.md).

## Penafian

- Proyek ini hanya untuk pembelajaran dan hiburan. Memakainya untuk menyamar sebagai orang lain, menipu, melecehkan, atau tujuan ilegal apa pun dilarang; pengguna menanggung tanggung jawab penuh.
- Minta izin pemegang hak sebelum memakai model suara orang lain; memakai suara orang atau karakter nyata bisa memengaruhi hak orang lain. Beri label konten sintetis bila hukum mewajibkannya.
- Di atas adalah pengingat penggunaan, bukan nasihat hukum.

## Lisensi

[GPL-3.0](LICENSE). Pemberitahuan upstream dan pihak ketiga ada di [NOTICE.md](NOTICE.md).

Pengumuman, slot rekomendasi, masukan, dan statistik anonim opsional memakai Beacon SDK (MIT, lihat [beacon/LICENSE](beacon/LICENSE)); ia mati otomatis di build sumber atau lokal yang tidak disuntik alamat backend.
