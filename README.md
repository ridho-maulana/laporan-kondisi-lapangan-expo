# Aplikasi Laporan Kondisi Lapangan

Aplikasi mobile berbasis **React Native (Expo)** dan **TypeScript** untuk mencatat, memantau, mengelola, dan meninjau laporan kondisi lapangan secara *offline* menggunakan database lokal **SQLite** (`expo-sqlite`).

## Fitur Utama

- **Operasi CRUD Lengkap (Create, Read, Update, Delete):** Menambah laporan baru, menampilkan daftar laporan tersimpan (diurutkan dari data terbaru), mengubah laporan yang sudah ada, dan menghapus laporan dengan dialog konfirmasi.
- **Klasifikasi Status Kondisi:** Mendukung pilihan status `Aman`, `Perlu Perbaikan`, dan `Bahaya` dengan indikator warna yang jelas.
- **Pencatatan Waktu Otomatis:** Menyimpan tanggal dan jam pencatatan secara otomatis saat laporan dibuat.
- **Penyimpanan Lokal / Offline:** Data tersimpan di perangkat pada database `laporan_lapangan.db` sehingga tetap dapat diakses dan dikelola tanpa koneksi internet.

## Teknologi yang Digunakan

- **Framework & Bahasa:** React Native (Expo SDK), TypeScript (`.tsx` / `.ts`)
- **Database Lokal:** `expo-sqlite` (`openDatabaseAsync`, `execAsync`, `runAsync`, `getAllAsync`)
- **Komponen UI:** `SafeAreaView`, `FlatList`, `TextInput`, `TouchableOpacity`, `Alert`, `StyleSheet`

## Struktur Proyek

```text
LaporanLapangan/
├── App.tsx           # Antarmuka utama (form input, pilihan status, dan daftar laporan)
├── database.ts       # Konfigurasi koneksi SQLite, inisialisasi tabel, dan fungsi CRUD
├── app.json          # Konfigurasi aplikasi Expo
├── package.json      # Daftar dependensi dan skrip proyek
└── tsconfig.json     # Konfigurasi TypeScript
```

## Skema Database (`laporan_lapangan.db`)

Tabel `laporan` diinisialisasi otomatis saat aplikasi dijalankan:

| Kolom | Tipe Data | Keterangan |
| :--- | :--- | :--- |
| `id` | `INTEGER PRIMARY KEY AUTOINCREMENT` | ID unik setiap laporan |
| `lokasi` | `TEXT NOT NULL` | Nama lokasi atau titik pantau |
| `kondisi` | `TEXT NOT NULL` | Status kondisi (`Aman`, `Perlu Perbaikan`, `Bahaya`) |
| `deskripsi` | `TEXT` | Catatan atau detail temuan di lapangan |
| `tanggal` | `TEXT NOT NULL` | Waktu pembuatan laporan |

## Cara Menjalankan Proyek

### 1. Prasyarat
- Node.js terpasang di komputer
- Aplikasi **Expo Go** terpasang di perangkat Android/iOS atau Android Emulator aktif

### 2. Instalasi Dependensi
Masuk ke folder proyek lalu pasang dependensi:

```bash
npm install
npx expo install expo-sqlite
```

### 3. Menjalankan Aplikasi
Jalankan server pengembangan Expo:

```bash
npx expo start
```

Pindai kode QR yang muncul di terminal menggunakan aplikasi **Expo Go** (atau jalankan di Android Emulator).

> **Catatan:** Karena menggunakan `expo-sqlite` untuk penyimpanan lokal perangkat, pengujian disarankan dilakukan langsung di perangkat mobile atau emulator (bukan mode web).

## Informasi Akademik

- **Mata Kuliah:** Pemrograman Mobile
- **Topik:** Implementasi CRUD SQLite pada React Native (Expo) dengan TypeScript
