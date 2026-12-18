# Changelog

## [1.0.0] - 2026-12-14
### Added
- File `Sistem Absensi Intern Batch 16` dengan 9 tab utama + `Data_Dictionary` + `AI_Summary (Archive)`.
- Menarik data HRD via `IMPORTRANGE` (tab `Raw`, 8 kolom).
- `Roster` 38 intern, `Libur` 2026–2027, `Kalender` sampai 31 Des 2027.
- `Data_Clean`: normalisasi nama, pemisahan tanggal/jam, penanda terlambat (logika jam ganti hari).
- `Kunci` & `Fact_Harian`: 532+ baris (kombinasi intern × hari kerja).
- Validasi s.d. 11 Des 2026: 393 hadir (73,9%), 363 tepat waktu / 30 terlambat, mood rata-rata 3,93.
- Looker Studio: 4 halaman (Ringkasan, Per Intern, Pola & Mood, Rekap Bulanan), filter report-level, 11 calculated field.
- `Data_Dictionary`: penjelasan seluruh tab dan kolom untuk HRD.
- `PANDUAN_HRD.md`: panduan lengkap penggunaan spreadsheet.
- Integrasi Gemini API via Apps Script (`generateAttendanceSummary`) untuk rangkuman otomatis (diuji, ditunda tampilannya di Looker).
- Trigger otomatis (Time-driven) untuk menjalankan rangkuman setiap malam.

### Fixed
- Bug `Mood Rendah` yang menghitung hari kosong sebagai mood rendah (`ISNUMBER` & `AVERAGEIFS`).
- Error `TEXT vs NUMBER` di Looker (flag dari Sheets).
- Pivot Table Heatmap (`Tanggal_Label` / `Tanggal_Pivot`).
- Error `Unknown dimension or metric id` akibat menghapus field turunan (`Slot_Final`, `Tanggal_Pivot`).
- Error `ARRAY_LITERAL` saat menambahkan Jam/Mood ke rumus `LET` (dikembalikan ke rumus dasar, Jam/Mood ditunda).

### Lessons Learned
- Menghapus field turunan di Looker menyebabkan error pada calculated field.
- Locale Indonesia memakai pemisah titik koma; harus US (koma).
- `ARRAYFORMULA` dengan `VLOOKUP`/`MATCH` rentan gagal jika urutan data acak atau ada satu baris tidak cocok.
- Fitur AI di Looker terbatas untuk teks panjang; lebih baik ditunda atau ditampilkan sebagai lampiran.