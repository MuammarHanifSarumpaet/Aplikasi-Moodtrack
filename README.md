# Aplikasi-Moodtrack
Mood Tracker App adalah aplikasi berbasis Flutter yang digunakan untuk mencatat dan memantau suasana hati (mood) pengguna secara harian. Aplikasi ini membantu pengguna memahami pola emosi melalui pencatatan jurnal dan visualisasi statistik.

1. Fitur Utama :
- Pencatatan mood harian menggunakan emoji
- Catatan jurnal harian
- Upload foto
- Riwayat mood & kalender
- Insight & statistik mood
= Mood streak (konsistensi pencatatan)
- Basic error handling

2. Cara Menjalankan Aplikasi
Prasyarat
- Flutter SDK (stable)
- Android Studio / VS Code
- Emulator Android atau device fisik
- flutter pub get
- flutter run

3. Database Schema:
Aplikasi menggunakan SQLite sebagai database lokal.
Tabel: moods
Field	Type	Keterangan
id	INTEGER	Primary key (auto increment)
mood	TEXT	Emoji atau label mood
mood_level	INTEGER	Tingkat mood
category	TEXT	Kategori mood
date	TEXT	Tanggal pencatatan (ISO format)
image_path	TEXT	Path gambar (opsional)

4. Image Handling
- Gambar diambil menggunakan image_picker
- Disimpan di local storage
- Path gambar dicatat di database

5. Teknologi yang Digunakan
- Flutter & Dart
- SQLite (sqflite)
- Provider (State Management)
- Image Picker
- Local Storage

6. Link APK/AAB untuk testing dan Video Presentasi

Nama: Muammar Hanif Sarumpaet
NIM : A11.2022.14598
