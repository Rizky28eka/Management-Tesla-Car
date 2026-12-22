<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Setrum: aplikasi pendamping mobil listrik beranimasi

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Setrum adalah aplikasi pendamping mobil listrik. Satu layar berpindah antara tampilan kunci, pengisian daya, suhu, dan ban, dan setiap perpindahan menganimasikan gambar mobil serta kontrol di sekitarnya.

**Bentuk produk:** aplikasi seluler Android dan iOS. Ini studi animasi yang terinspirasi aplikasi mobil listrik, tidak terhubung ke mobil mana pun.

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

Aplikasi pendamping menunjukkan perubahan keadaan, seperti pintu terkunci atau baterai terisi, lewat gerak. Proyek ini membuat transisi itu secara manual dengan AnimationController dan aset SVG.

## Fitur

**Kontrol**
- Kunci dan buka pintu, kap mesin, dan bagasi.
- Tampilan pengisian baterai.
- Suhu dengan mode dingin dan panas.
- Tampilan tekanan ban.

**Gerak**
- Transisi beranimasi antar tab dengan AnimationController.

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
| Bahasa dan framework | Flutter, Dart (SDK `>=2.12.0 <3.0.0`) |
| Antarmuka | flutter_svg |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 2.0 (Dart SDK `>=2.12.0 <3.0.0`). Flutter 3.10 ke atas memakai Dart 3, jadi naikkan batas SDK di `pubspec.yaml` dulu bila memakai Flutter terbaru.

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/setrum.git
cd setrum
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
