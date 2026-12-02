# ⚡ HardcorezForge

<p align="center">
  <img src="assets/images/app_logo.png" alt="Logo HardcorezForge" width="120" height="120" />
</p>

<p align="center">
  <strong>Suite Office Mobile 100% Offline & Privat untuk Android</strong><br>
  <em>Editor Dokumen • Spreadsheet & Mesin Rumus • Presentasi Slide • Pembaca & Tanda Tangan PDF</em>
</p>

<p align="center">
  <a href="README.md">English</a> | Bahasa Indonesia
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Versi-v1.0.4-10B981?style=for-the-badge" alt="Versi v1.0.4" />
  <img src="https://img.shields.io/badge/Flutter-Mobile-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-3.9%2B-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/Android-Native_Engine-3DDC84?style=for-the-badge&logo=android&logoColor=black" alt="Android" />
  <img src="https://img.shields.io/badge/Privasi-100%25_Offline-00C853?style=for-the-badge" alt="100% Offline" />
  <img src="https://img.shields.io/badge/Lisensi-MIT-blue?style=for-the-badge" alt="Lisensi MIT" />
</p>

---

## 🌟 Mengapa HardcorezForge?

Sebagian besar aplikasi office mobile komersial mewajibkan login cloud, mengunggah draf pribadi ke server pihak ketiga, atau membatasi fitur dengan langganan.

**HardcorezForge bekerja sepenuhnya di perangkat:**
- 🛡️ **100% Offline & Privat:** Pengeditan dokumen, rumus spreadsheet, slide presentasi, dan tanda tangan PDF diproses lokal di perangkat.
- ⚡ **Ringan & Tanpa Langganan:** Tanpa telemetri, tanpa iklan, dan tanpa batasan berbayar.
- 📂 **Pemindaian Penyimpanan Otomatis:** Menemukan dokumen di folder Download, Documents, Telegram, SD card, hingga folder WhatsApp multi-akun secara otomatis.

---

## 🚀 Fitur Utama

### 1. 📝 Editor Dokumen (Word / Docs)
- **Format Teks Kaya:** Toggle cepat untuk bold, italic, underline, daftar poin, daftar bernomor, dan heading.
- **Statistik Kata Real-Time:** Penghitung kata, karakter, dan estimasi waktu baca.
- **Ekstraksi Native DOCX & ODT:** Membaca file Microsoft Word (`.docx`) dan OpenDocument (`.odt`) langsung di perangkat tanpa SDK pihak ketiga berukuran besar.
- **Ekspor Fisik:** Simpan dokumen langsung ke penyimpanan sebagai teks polos (`.txt`) atau Markdown (`.md`).

### 2. 📊 Studio Spreadsheet (Excel / Sheets)
- **Grid Kalkulasi Interaktif:** Kanvas tabel halus dengan huruf kolom dan nomor baris.
- **Mesin Rumus:** Mendukung ekspresi matematika (`+`, `-`, `*`, `/`), referensi sel, serta fungsi rentang: `=SUM(...)`, `=AVG(...)`, `=COUNT(...)`, `=MIN(...)`, `=MAX(...)`.
- **Parser Native CSV & XLSX:** Ekstraksi XML native Kotlin untuk spreadsheet `.xlsx` dan data tabular (`.csv`, `.tsv`).
- **Ekspor CSV Nyata:** Mengekspor spreadsheet langsung menjadi file `.csv` di folder `Documents` perangkat.

### 3. 📽️ Studio Presentasi (PowerPoint / Slides)
- **Desainer Slide:** Buat, susun ulang, dan sunting slide dengan judul, poin isi, serta catatan pembicara.
- **Tema Dinamis & Layar Penuh:** Pilihan palet warna slide dan pemutar layar penuh dengan gestur geser.

### 4. ✍️ Pembaca PDF & Studio Tanda Tangan Digital Native
- **Penampil PDF Terakselerasi Hardware:** Ditenagai `PdfRenderer` native Android.
- **Kanvas Tanda Tangan & Stempel:** Gambar tanda tangan dengan ketebalan garis variabel, undo/simpan, serta stempel cepat (*Approved*, *Paid*, *Confidential*, *Verified*).
- **Permanenkan Tanda Tangan ke PDF:** Menanamkan tanda tangan, stempel, dan tanggal langsung ke halaman PDF memakai `android.graphics.pdf.PdfDocument`, dengan opsi **Timpa File Asli** atau **Simpan Sebagai File Baru** (`[nama_asli]_signed.pdf`).
- **Berbagi Aman via FileProvider:** Bagikan file melalui URI `content://`.

### 5. 📂 Pemindai Dokumen Universal & Pembaca Markdown
- **Penemuan Dokumen Otomatis:** Memindai Download, Documents, Telegram, dan WhatsApp (pribadi, Business, multi-akun) lengkap dengan pencarian cepat dan filter tipe file.
- **Pembaca Markdown:** Penampil bawaan untuk berkas `.md`.

---

## 🛠️ Tech Stack

| Lapisan | Teknologi |
| --- | --- |
| UI & Framework | Flutter (Dart `^3.9.2`), Material 3 |
| Package | `path_provider` (`^2.1.5`), `intl` (`^0.20.3`), `file_picker` (`^11.0.3`) |
| Engine Native Android | Kotlin `MethodChannel`, `PdfRenderer`, `android.graphics.pdf.PdfDocument`, parser native ZIP/XML `.docx`/`.xlsx`, `androidx.core.content.FileProvider` |
| Linting | `flutter_lints` (`^5.0.0`) |

---

## ⚙️ Prasyarat & Cara Menjalankan (Windows PowerShell)

### Prasyarat
- Flutter SDK (Dart `^3.9.2`)
- Java JDK 11+
- Android SDK

### Clone & Jalankan

```powershell
git clone https://github.com/Zettt416/HardcorezForge.git
Set-Location HardcorezForge
flutter pub get
flutter run
```

---

## 📦 Unduh / APK / Rilis

- **Rilis GitHub:** Belum ada rilis GitHub yang dipublikasikan.
- **APK Siap Pasang di Repo:** [release/HardcorezForge.apk](release/HardcorezForge.apk?raw=true).
- **OS Minimal:** Android (mengikuti `minSdkVersion` default Flutter).
- **Catatan instalasi:** Jika memasang APK secara *sideload* di Android, aktifkan izin **Instal aplikasi tidak dikenal** (*unknown sources*) di pengaturan perangkat atau pasang via ADB (`adb install -r release\HardcorezForge.apk`).
- **Build APK Produksi Lokal (PowerShell):**

```powershell
flutter build apk --release
```

Lokasi output: `build\app\outputs\flutter-apk\app-release.apk`.

---

## 📁 Struktur Proyek

```text
lib/
├── core/
│   ├── models/         # Model data dokumen dan serialisasi JSON
│   ├── theme/          # Palet AppTheme, tipografi, dan mode gelap/terang
│   └── utils/          # Platform channel (PDF renderer, parser XLSX/DOCX, share native)
├── data/
│   ├── device_document_scanner.dart  # Pemindai dokumen otomatis lintas folder
│   └── document_repository.dart      # Persistensi dokumen lokal
├── features/
│   ├── home/           # Hub utama, kartu aksi cepat, dan peramban dokumen
│   ├── markdown/       # Pembaca Markdown
│   ├── pdf_tools/      # Penampil PDF, pembakaran tanda tangan fisik, dan opsi simpan
│   ├── presentation/   # Editor dan pemutar slide presentasi
│   ├── signature/      # Kanvas gambar tanda tangan dan alat stempel
│   ├── splash/         # Layar pembuka aplikasi
│   ├── spreadsheet/    # Tampilan grid, mesin rumus, dan ekspor CSV
│   └── word_editor/    # Editor teks kaya dengan ekspor fisik
└── main.dart           # Titik masuk aplikasi
```

---

## 🧪 Pengujian & Quality Check

```powershell
flutter analyze
```

*(Catatan: folder `test/` saat ini belum memiliki berkas pengujian otomatis.)*

---

## 🏷️ Versioning

Menggunakan Semantic Versioning (`vMAJOR.MINOR.PATCH`):
- Versi aktif di `pubspec.yaml`: **`v1.0.4`** (`versionName: 1.0.4`, `versionCode: 5`).

---

## 📄 Lisensi

Proyek ini berlisensi open-source **MIT License** — lihat file [LICENSE](LICENSE) untuk ketentuan lengkap.
