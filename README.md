# Dashboard Daily Attendance Intern Batch 16

![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?style=flat&logo=google-sheets&logoColor=white)
![Looker Studio](https://img.shields.io/badge/Looker%20Studio-4285F4?style=flat&logo=looker&logoColor=white)
![Google Apps Script](https://img.shields.io/badge/Google%20Apps%20Script-4285F4?style=flat&logo=google&logoColor=white)
![Status](https://img.shields.io/badge/status-production%20ready-brightgreen)

Dashboard otomatis untuk memantau kehadiran harian intern Batch 16 di Soko Financial. Pipeline data dibangun dari **Google Form → Google Sheets (Engine) → Looker Studio**, dengan dukungan opsional Gemini API untuk rangkuman otomatis.

---

## Table of Contents

- [Latar Belakang](#latar-belakang)
- [Solusi](#solusi)
- [Arsitektur Data](#arsitektur-data)
- [Aturan Hitung](#aturan-hitung)
- [Hasil Validasi](#hasil-validasi)
- [Cara Menjalankan / Replikasi](#cara-menjalankan--replikasi)
- [Dokumentasi & Panduan](#dokumentasi--panduan)
- [Rencana Pengembangan](#rencana-pengembangan)
- [Catatan Privasi](#catatan-privasi)
- [Link Dashboard](#link-dashboard)

---

## Latar Belakang

Tim HROD Soko Financial membutuhkan dashboard otomatis untuk memantau kehadiran intern Batch 16 secara *real-time*. Sebelumnya, rekap dilakukan manual dari Google Form, memakan waktu dan rawan *human error*.

## Solusi

Membangun *pipeline* data:

**Google Form → Google Sheets (Engine) → Looker Studio**

| Komponen | Fungsi |
|:---|:---|
| **Google Sheets** | Berfungsi sebagai *engine*: membersihkan data, menerapkan aturan hitung, membuat tabel fakta. |
| **Looker Studio** | Digunakan untuk visualisasi interaktif (4 halaman: Ringkasan, Per Intern, Pola & Mood, Rekap Bulanan). |
| **Gemini API (opsional)** | Via Apps Script untuk menghasilkan rangkuman eksekutif otomatis. |

## Arsitektur Data

### Data Pipeline

```mermaid
flowchart TD
    A["Google Form<br/>(HRD, view-only)"] --> B["Raw<br/>(IMPORTRANGE)"]
    B --> C["Data_Clean"]
    C --> D["Kunci"]
    D --> E["Fact_Harian"]
    E --> F["Looker Studio"]
    C --> G["Cek_Data"]
    E --> H["AI_Summary<br/>(Gemini, opsional)"]

    classDef source fill:#E8F5E9,stroke:#34A853,color:#1B5E20
    classDef process fill:#E3F2FD,stroke:#4285F4,color:#0D47A1
    classDef output fill:#F3E5F5,stroke:#8E24AA,color:#4A148C

    class A,B source
    class C,D,G process
    class E,F,H output
```

### Data Processing Layers

| Layer | Fungsi |
|:---|:---|
| `Raw` | Data mentah dari HRD via `IMPORTRANGE`. |
| `Data_Clean` | Normalisasi nama, pemisahan tanggal/jam, penanda terlambat. |
| `Kunci` | Kombinasi Intern × Hari Kerja. |
| `Fact_Harian` | Tabel fakta (1 baris = 1 intern × 1 hari kerja). |
| `Looker Studio` | Membaca `Fact_Harian` dan menghitung metrik persentase. |

## Aturan Hitung

| Parameter | Aturan |
|:---|:---|
| Hari kerja | Senin–Jumat, minus libur nasional/cuti bersama. |
| Submit dobel | Dihitung 1 kehadiran. |
| Submit terlambat | Submit ≥ 21.00 = Terlambat. |
| Jam ganti hari | Submit 00.00–05.59 dihitung untuk hari sebelumnya (jam ganti hari = 6). |
| Batch dan divisi | Diambil dari `Roster` (bukan Form). |
| Status hari berjalan | Hari ini sebelum 21.00 memakai `Final = 0` (status "Belum Mengisi"). |

## Hasil Validasi

**Data tervalidasi hingga 11 Des 2026**

| Metrik | Hasil |
|:---|---:|
| Hari kerja | 14 |
| Total baris data | 532 |
| Jumlah intern | 38 |
| Kehadiran | 393 / 532 (73,9%) |
| Tepat waktu | 363 |
| Terlambat | 30 |
| Rata-rata mood | 3,93 |

### Intern yang Belum Pernah Submit

Terdapat 3 intern yang belum pernah melakukan submit:

1. Nasywa Siti Nabilah
2. Adelia Nurrahmi
3. Gregorius Yordan Haryanto

## Cara Menjalankan / Replikasi

### 1. Persiapan Google Sheets

1. Buat Google Sheets baru, beri nama `Sistem Absensi Intern Batch 16`.
2. Buat 9 tab: `Setting`, `Raw`, `Roster`, `Libur`, `Kalender`, `Data_Clean`, `Kunci`, `Fact_Harian`, `Cek_Data`.
3. Ubah locale ke **United States** dan timezone ke **Jakarta** (File → Settings).

### 2. Konfigurasi Data

4. Isi tab `Setting` (tanggal mulai, batas jam, jam ganti hari, URL file HRD).
5. Di tab `Raw`, tempel rumus `IMPORTRANGE` dan klik **Allow access**.
6. Isi `Roster` (38 intern), `Libur`, dan biarkan `Kalender` bekerja otomatis.

### 3. Implementasi Pipeline

7. Salin rumus dari folder `formulas/` ke masing-masing tab.
8. Hubungkan Looker Studio ke tab `Fact_Harian` (konektor Google Sheets).
9. Buat calculated field sesuai dokumentasi di `docs/aturan_hitung.md`.
10. (Opsional) Aktifkan Apps Script untuk integrasi Gemini API.

## Dokumentasi & Panduan

| File / Folder | Deskripsi |
|:---|:---|
| `docs/hrd_guide_ppt.pdf` | Panduan lengkap untuk tim HROD. |
| `docs/aturan_hitung.md` | Detail aturan bisnis. |
| `docs/screenshots/` | Tangkapan layar dashboard (data diblur). |
| `formulas/` | Kumpulan rumus per tab. |
| `CHANGELOG.md` | Riwayat pengembangan dan *lessons learned*. |

## Rencana Pengembangan

- Integrasi Gemini API via Apps Script untuk rangkuman otomatis (sudah diuji, ditunda karena keterbatasan tampilan Looker).
- Ekspor PDF otomatis via Looker Schedule Delivery.
- Trigger otomatis (time-driven) untuk menjalankan rangkuman setiap malam.

## Catatan Privasi

Repo ini bersifat publik untuk keperluan portofolio. Data pribadi (nama, email) telah dianonimkan pada CSV snapshot dan diblur pada screenshot. Link dashboard Looker Studio tidak dicantumkan; dashboard tersedia atas permintaan (private).

## Link Dashboard

- **Looker Studio:** *Dashboard tersedia atas permintaan (private).*

---

<p align="center">
  <sub>Dashboard Daily Attendance Intern Batch 16 · Soko Financial</sub>
</p>
