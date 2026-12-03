# Changelog

Semua perubahan penting pada MapMate dicatat di file ini.
Format mengacu pada [Keep a Changelog](https://keepachangelog.com/id/1.1.0/) dan [Semantic Versioning](https://semver.org/).

## [0.2.0-beta] - 2026-12-03

### Ditambahkan
- **AI Lokal 100% Offline (Ollama / LM Studio)**: jalankan analisis GIS langsung di komputer lokal (`localhost`) tanpa API key dan tanpa mengirim metadata peta ke cloud.
- **Template Analisis GIS Interaktif (FR-9.3)**: 8 template siap pakai (ID & EN: Buffer & Clip Fasum, Hitung Luas Kecamatan, Overlay RDTR, Analisis KRB Bencana, Aksesibilitas Multi-Ring, Statistik Zonal Raster, Audit QA/QC CRS, Ekspor Layout) lengkap dengan tombol **Template** di composer, perintah `/template`, dan form parameter otomatis yang menyarankan nama `@layer` aktif.
- **Mode Belajar & Tombol "Jelaskan" (FR-9.2)**: toggle Mode Belajar di Pengaturan & composer bar agar AI menjelaskan konsep GIS, alasan pemilihan tool, dan bedah kode ArcPy di setiap langkah, plus tombol **"Jelaskan langkah & kode"** pada kartu hasil dan Tab Log.
- **Lokalisasi Penuh Bahasa Indonesia & English (FR-9.1, NFR-8)**: ganti bahasa UI, daftar template, dan system prompt (`system_id.md` / `system_en.md`) secara langsung tanpa restart ArcGIS Pro.
- **Tingkat Izin Eksekusi Lengkap & Opt-in Overwrite (FR-6.2, FR-7.4)**: pilihan *Tanya setiap aksi*, *Otomatis untuk output baru*, *Tanpa Python*, dan *Read-only* dengan badge indikator di header; aksi berisiko/destruktif, `run_python`, dan `allow_overwrite: true` tetap selalu mewajibkan konfirmasi ganda + peringatan merah.
- **Penyamaran Path Otomatis & Audit Privasi (FR-10.2, FR-10.3)**: path lokal Windows, UNC share, connection string SDE, dan literal SQL disamarkan otomatis sebelum dikirim ke AI; banner privasi kontekstual saat ganti provider + tombol **Audit Privasi** di Tab Log untuk memeriksa payload terakhir.
- **Ribbon Tab Lengkap (FR-2.1)**: tombol **Open Panel**, **Log**, dan **Settings** langsung di tab ribbon `MapMate` ArcGIS Pro.
- **Dukungan Multi-Versi ArcGIS Pro 3.4–3.8**: build dan installer mendukung ArcGIS Pro 3.4, 3.5, 3.6, 3.7, dan 3.8.

### Diubah
- Keamanan eksekusi diperketat: AST guard pada `run_python`, enkripsi kredensial Windows DPAPI v2 dengan entropy terpisah & zero-fill memori, serta verifikasi tanda tangan ECDSA P-256.

## [0.1.4-beta] - 2026-11-30

### Diubah
- Pencarian web kini satu jalur. Saat Mode online aktif (OpenRouter atau Gemini API), `web_search` memakai pencarian bawaan provider.
- Daftar sumber hanya memuat sumber yang relevan (domain resmi untuk data statistik).
- Agent lebih ringkas dengan satu rencana persetujuan.

## [0.1.3-beta] - 2026-11-30

### Diperbaiki
- Installer auto-update kini dijalankan memakai folder TEMP user Windows biasa.

## [0.1.2-beta] - 2026-11-30

### Ditambahkan
- Mode online, `web_search`, `web_fetch`, sumber sitasi tabel, dan hapus riwayat chat per project (`/hapus`).

## [0.1.1-beta] - 2026-11-30

### Ditambahkan
- Aktivasi kode akses Nawan Spatial dan desain ulang panel chat minimal.

## [0.1.0-beta] - 2026-11-29

### Ditambahkan
- Build multi-versi ArcGIS Pro, installer Inno Setup per-user, auto-update SHA-256, panel WebView2 tema terang/gelap, sesi `.aprx`, Tab Log + ekspor `.py`/`.md`, dan katalog tool agent lengkap.
