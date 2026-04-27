# 📄 Laporan Magang JTI POLINEMA

![Build Status](https://github.com/FarrelAD/Laporan-Magang-JTI-POLINEMA/actions/workflows/compile-latex.yml/badge.svg)

Template LaTeX untuk Laporan Magang Industri Jurusan Teknologi Informasi Politeknik Negeri Malang. Dirancang agar mudah diedit dan dibagikan.

## 🚀 Fitur Utama
- **Automated Build**: Dilengkapi dengan GitHub Actions untuk pembuatan PDF otomatis.
- **Standar JTI**: Format penomoran, margin, dan struktur sesuai dengan panduan magang JTI.
- **Modern Workflow**: Mendukung `latexmk` dan `biber` untuk manajemen sitasi APA style yang lancar.

## 🛠️ Cara Menggunakan

### 1. Edit via VS Code (Direkomendasikan)
1. Install extension **LaTeX Workshop**.
2. Buka folder ini di VS Code.
3. Edit file di dalam folder `contents/chapters/`.
4. Tekan `Ctrl+Alt+B` untuk build (LaTeX Workshop akan menggunakan `.latexmkrc` secara otomatis).

### 2. Build via Command Line
Jika Anda memiliki TeX Live atau MiKTeX terinstall:
```bash
latexmk -pdf main.tex
```

### 3. Build Otomatis via GitHub
Setiap kali Anda melakukan `push` ke repository ini, GitHub Actions akan secara otomatis mencoba membangun PDF-nya. Anda dapat mengunduh hasilnya di tab **Actions**.

## 📁 Struktur Folder
- `contents/preamble.tex`: Konfigurasi paket dan format dokumen.
- `contents/formatter/`: File cover, pengesahan, abstrak, dll.
- `contents/chapters/`: Isi utama laporan (Bab I - VI).
- `assets/`: Folder untuk gambar dan logo.
- `references.bib`: Database sitasi (BibLaTeX).

## 📝 Catatan
Template ini menggunakan engine `pdflatex` dengan backend `biber` untuk sitasi. Pastikan editor Anda dikonfigurasi untuk menggunakan `biber` bukan `bibtex`.
