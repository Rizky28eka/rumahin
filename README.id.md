<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Rumahin: aplikasi pasar properti

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Rumahin adalah antarmuka pasar properti. Pengguna memilih peran, masuk, menjelajah rumah, apartemen, vila, kantor, dan tanah per kategori, membuka listing, memantau portofolio, dan memakai kalkulator keuangan.

**Bentuk produk:** aplikasi seluler Android dan iOS. Ini studi UI dengan listing contoh, bukan layanan properti.

## Daftar isi

- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Latar belakang

Aplikasi properti memadukan penjelajahan dengan urusan uang. Proyek ini membuat kedua sisi, katalog listing dan portofolio investor dengan kalkulator serta laporan keuangan.

## Fitur

**Jelajah**
- Halaman awal, pemilih peran, dan masuk.
- Beranda dengan carousel dan kategori seperti Rumah, Apartemen, Penthouse Villa, Gedung Kantor, dan Lahan.
- Detail listing dan favorit.

**Portofolio**
- Daftar dan detail portofolio.
- Kalkulator keuangan dan laporan keuangan.
- Profil dengan notifikasi, bahasa, kata sandi, dan bantuan.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Layar Flutter"]
    S --> W["Widget dan tema bersama"]
    S --> D["Data contoh di Dart<br/>tanpa back end"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |
| Antarmuka | Google Fonts, carousel_slider |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.10 atau rilis 3.x yang lebih baru (Dart SDK `>=3.0.2 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/rumahin.git
cd rumahin
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
