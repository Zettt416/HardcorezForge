# ⚡ HardcorezForge

<p align="center">
  <img src="assets/images/app_logo.png" alt="HardcorezForge Logo" width="120" height="120" />
</p>

<p align="center">
  <strong>100% Offline, Privacy-First Mobile Office Suite for Android</strong><br>
  <em>Word Processor • Spreadsheet Calculation Engine • Slide Presentations • PDF Sign & Digital Stamps</em>
</p>

<p align="center">
  English | <a href="README.id.md">Bahasa Indonesia</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-v1.0.4-10B981?style=for-the-badge" alt="Version v1.0.4" />
  <img src="https://img.shields.io/badge/Flutter-Mobile-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-3.9%2B-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/Android-Native_Engine-3DDC84?style=for-the-badge&logo=android&logoColor=black" alt="Android" />
  <img src="https://img.shields.io/badge/Privacy-100%25_Offline-00C853?style=for-the-badge" alt="100% Offline" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="MIT License" />
</p>

---

## 🌟 Why HardcorezForge?

Most commercial mobile office applications require cloud logins, upload private drafts to third-party servers, or gate features behind subscriptions.

**HardcorezForge runs entirely on-device:**
- 🛡️ **100% Offline & Private:** Document editing, spreadsheet formulas, slide decks, and PDF signatures run locally on your hardware.
- ⚡ **Zero Bloat, Zero Subscriptions:** Lightweight performance with no telemetry or paywalls.
- 📂 **Universal Storage Discovery:** Scans Download, Documents, Telegram, SD cards, and multi-account WhatsApp document directories automatically.

---

## 🚀 Key Features

### 1. 📝 Document Editor (Word / Docs)
- **Rich Text Formatting:** Live toggle for bold, italic, underline, bullet lists, numbered lists, and heading levels.
- **Real-Time Word Statistics:** Integrated counter for words, characters, and estimated reading time.
- **Native DOCX & ODT Text Extraction:** Reads Microsoft Word (`.docx`) and OpenDocument (`.odt`) files directly on-device without bulky third-party SDKs.
- **Physical Document Export:** Exports documents directly to device storage as plain text (`.txt`) or Markdown (`.md`).

### 2. 📊 Spreadsheet Studio (Excel / Sheets)
- **Interactive Calculation Grid:** Smooth pan and scroll spreadsheet canvas with column letters and row indices.
- **Formula Engine:** Computes expressions, arithmetic operators (`+`, `-`, `*`, `/`), cell references, and range functions: `=SUM(...)`, `=AVG(...)`, `=COUNT(...)`, `=MIN(...)`, `=MAX(...)`.
- **Native CSV & XLSX Parser:** Native Kotlin XML extraction for `.xlsx` spreadsheets and delimited tabular data (`.csv`, `.tsv`).
- **Real CSV Export:** Exports spreadsheets directly to physical `.csv` files in the device `Documents` folder.

### 3. 📽️ Presentation Studio (PowerPoint / Slides)
- **Visual Deck Designer:** Build, reorder, and edit slides with titles, bullet points, and speaker notes.
- **Dynamic Theming & Fullscreen Mode:** Curated slide color palettes and distraction-free swipe playback.

### 4. ✍️ PDF Reader & Native Digital Signature Studio
- **Hardware-Accelerated PDF Viewer:** Powered by Android's native `PdfRenderer`.
- **Custom Signature Pad & Stamp Badges:** Smooth variable-stroke drawing with undo/save plus quick-apply stamps (*Approved*, *Paid*, *Confidential*, *Verified*).
- **Physical Signature Burning:** Embeds signatures, stamps, and dates directly into PDF pages via `android.graphics.pdf.PdfDocument`, with **Replace Original File** or **Save as New File** (`[original]_signed.pdf`).
- **Android FileProvider Sharing:** Shares physical files safely using `content://` URIs.

### 5. 📂 Universal Device Document Scanner & Markdown Reader
- **Automatic Storage Discovery:** Scans Download, Documents, Telegram, and WhatsApp (personal, Business, multi-account) document directories with quick search and filter chips.
- **Markdown Reader:** Built-in viewer for `.md` files.

---

## 🛠️ Tech Stack

| Layer | Technology |
| --- | --- |
| UI & App Framework | Flutter (Dart `^3.9.2`), Material 3 |
| Packages | `path_provider` (`^2.1.5`), `intl` (`^0.20.3`), `file_picker` (`^11.0.3`) |
| Native Android Engine | Kotlin `MethodChannel`, `PdfRenderer`, `android.graphics.pdf.PdfDocument`, native ZIP/XML `.docx`/`.xlsx` parser, `androidx.core.content.FileProvider` |
| Linting | `flutter_lints` (`^5.0.0`) |

---

## ⚙️ Prerequisites & Getting Started (Windows PowerShell)

### Prerequisites
- Flutter SDK (Dart `^3.9.2`)
- Java JDK 11+
- Android SDK

### Clone & Run

```powershell
git clone https://github.com/Zettt416/HardcorezForge.git
Set-Location HardcorezForge
flutter pub get
flutter run
```

---

## 📦 Download / APK / Releases

- **GitHub Releases:** No GitHub Release has been published yet.
- **Prebuilt APK in Repo:** [release/HardcorezForge.apk](release/HardcorezForge.apk?raw=true).
- **Minimum OS:** Android (Flutter default `minSdkVersion`).
- **Installation note:** When sideloading the APK on Android, enable **Install unknown apps** (*unknown sources*) in system settings or install via ADB (`adb install -r release\HardcorezForge.apk`).
- **Build Production APK Locally (PowerShell):**

```powershell
flutter build apk --release
```

Output path: `build\app\outputs\flutter-apk\app-release.apk`.

---

## 📁 Project Structure

```text
lib/
├── core/
│   ├── models/         # Document data models and JSON serialization
│   ├── theme/          # AppTheme palette, typography, and dark/light modes
│   └── utils/          # Platform channels (PDF renderer, XLSX/DOCX parser, native sharing)
├── data/
│   ├── device_document_scanner.dart  # Multi-directory auto document scanner
│   └── document_repository.dart      # Local document persistence
├── features/
│   ├── home/           # Main hub, quick action cards, and document browser
│   ├── markdown/       # Markdown reader
│   ├── pdf_tools/      # PDF viewer, physical signature burning, and save options
│   ├── presentation/   # Slide presentation editor and player
│   ├── signature/      # Signature drawing canvas and stamp tool
│   ├── splash/         # Startup splash screen
│   ├── spreadsheet/    # Grid view, formula engine, and CSV export
│   └── word_editor/    # Rich document text editor with physical export
└── main.dart           # App entry point
```

---

## 🧪 Testing & Quality Check

```powershell
flutter analyze
```

*(Note: `test/` currently contains no automated test files yet.)*

---

## 🏷️ Versioning

Follows Semantic Versioning (`vMAJOR.MINOR.PATCH`):
- Active version in `pubspec.yaml`: **`v1.0.4`** (`versionName: 1.0.4`, `versionCode: 5`).

---

## 📄 License

This project is open-source under the **MIT License** — see [LICENSE](LICENSE) for full terms.
