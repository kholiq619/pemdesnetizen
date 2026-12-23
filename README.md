# Desa Netizen

Web peta desa fiksi untuk follower Instagram [@pemdesnetizen](https://instagram.com/pemdesnetizen).
Web statis (`index.html` dan gambar di folder `img/`), tanpa proses build. Buka langsung di browser atau terbitkan lewat GitHub Pages.

## Memperbarui isi tiap episode

Semua data ada di awal bagian `<script>` di `index.html`:

- `W`: warga, `["username", "warna rumah", lantai, "ekstra", "peran"]`
- `J`: lowongan, `["posisi", "tempat", "pemberi kerja"]`
- `N`: kabar, `["Hari ke-", "isi kabar"]`
- `V`: pilihan voting, `["nama", suara awal]`

Teks "Hari 9", kas desa, dan "Hari 1 sampai 9" ditulis langsung di HTML, jadi ubah manual.

Konten ini hiburan dan simulasi desa fiksi, bukan akun resmi pemerintah desa.
