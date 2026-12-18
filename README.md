# Dashboard Daily Attendance Intern Batch 16

## Latar Belakang
Tim HROD Soko Financial membutuhkan dashboard otomatis untuk memantau kehadiran intern Batch 16 secara *real-time*. Sebelumnya, rekap dilakukan manual dari Google Form, memakan waktu dan rawan *human error*.

## Solusi
Membangun *pipeline* data: **Google Form → Google Sheets (Engine) → Looker Studio**.
- **Google Sheets** berfungsi sebagai *engine*: membersihkan data, menerapkan aturan hitung, membuat tabel fakta.
- **Looker Studio** digunakan untuk visualisasi interaktif (4 halaman: Ringkasan, Per Intern, Pola & Mood, Rekap Bulanan).

## Arsitektur Data
1. `Raw`: Data mentah dari HRD via `IMPORTRANGE`.
2. `Data_Clean`: Normalisasi nama, pemisahan tanggal/jam, penanda terlambat.
3. `Kunci`: Kombinasi Intern × Hari Kerja.
4. `Fact_Harian`: Tabel fakta (1 baris = 1 intern × 1 hari kerja).
5. `Looker Studio`: Membaca `Fact_Harian` dan menghitung metrik persentase.

## Aturan Hitung
- Hari kerja: Senin–Jumat, minus libur nasional/cuti bersama.
- Submit dobel dihitung 1 kehadiran.
- Submit ≥ 21.00 = Terlambat.
- Submit 00.00–05.59 dihitung untuk hari sebelumnya (jam ganti hari = 6).
- Batch dan divisi diambil dari `Roster` (bukan Form).
- Hari ini sebelum 21.00 memakai `Final = 0` (status "Belum Mengisi").

## Hasil Validasi (s.d. 11 Des 2026)
- 14 hari kerja, 532 baris data (38 intern × 14 hari).
- Kehadiran: 393 dari 532 (73,9%).
- Tepat waktu: 363, Terlambat: 30.
- Rata-rata mood: 3,93.
- 3 intern belum pernah submit: Nasywa Siti Nabilah, Adelia Nurrahmi, Gregorius Yordan Haryanto.

## Dokumentasi & Panduan
- `docs/hrd_guide_ppt.pdf`: Panduan lengkap untuk tim HROD.
- `docs/aturan_hitung.md`: Detail aturan bisnis.
- `formulas/`: Kumpulan rumus per tab.
- `CHANGELOG.md`: Riwayat pengembangan dan *lessons learned*.

## Rencana Pengembangan
- Integrasi Gemini API via Apps Script untuk rangkuman otomatis (sudah diuji, ditunda karena keterbatasan tampilan Looker).
- Ekspor PDF otomatis via Looker Schedule Delivery.

## Link Dashboard
- Looker Studio: Dashboard tersedia atas permintaan (private)
