# Dompet Gery · demo

Dashboard keuangan pribadi satu layar, dibuat sebagai satu file HTML tanpa framework.
Semua angka di sini adalah **angka contoh**. Versi asli tersambung ke Google Sheet pribadi dan disimpan di repo privat.

**Coba langsung:** buka `index.html` di browser.

![Ringkasan](screenshots/ringkasan.png)

## Fitur

- **Ringkasan bulan ini:** sisa uang, catatan terakhir, grafik pengeluaran harian, status pemasukan, pengeluaran per kategori, total aset, tabungan SPP, dan sumber pemasukan.
- **Laporan tahunan:** grafik pemasukan dan pengeluaran per bulan (klik bar untuk melihat angkanya), ringkasan setahun, dan pilihan tahun.
- **Investasi:** grafik lingkaran 3D pembagian aset, tabel portofolio, untung rugi, dan dividen.
- **Catat cepat:** pilih ikon (makan, bensin, gaji, saham, dan lainnya), isi angka, simpan. Tanggal dan keterangan terisi otomatis, lalu muncul halaman berhasil dengan tanda centang.
- **Ilustrasi hidup:** pos damkar dengan mobil keluar masuk, motor, pejalan kaki, burung, dan langit siang atau malam sesuai jam WIB.
- **Tampilan HP:** tab di bawah layar, tombol + bulat, dan jendela Catat yang muncul dari bawah.
- Mode terang dan gelap mengikuti pengaturan perangkat, dan animasi berhenti kalau "kurangi gerakan" aktif.

| Laporan tahunan | Investasi |
|---|---|
| ![Laporan tahunan](screenshots/laporan-tahunan.png) | ![Investasi](screenshots/investasi.png) |

| HP | Catat |
|---|---|
| ![Tampilan HP](screenshots/hp.png) | ![Jendela Catat](screenshots/catat.png) |

## Teknologi

- HTML, CSS, dan JavaScript murni dalam satu file, dengan ilustrasi SVG dan animasi `requestAnimationFrame`.
- Versi asli membaca dan menulis ke Google Sheets: di Claude lewat konektor Google Sheets, dan di HP lewat Google Apps Script (`google.script.run`) yang hanya bisa dibuka pemiliknya.
- Di demo ini, catatan baru hanya tersimpan di halaman dan hilang saat halaman ditutup.
