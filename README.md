# Desa Netizen

Web peta desa fiksi untuk follower Instagram [@pemdesnetizen](https://instagram.com/pemdesnetizen).
Web statis (`index.html` dan gambar di folder `img/`), tanpa proses build. Buka langsung di browser atau terbitkan lewat GitHub Pages.

## Memperbarui isi tiap episode

Semua data ada di awal bagian `<script>` di `index.html`:

- `W`: warga, `["username", "warna rumah", lantai, "ekstra", "peran"]`
- `J`: lowongan, `["posisi", "tempat", "pemberi kerja"]`
- `N`: kabar, `["Hari ke-", "isi kabar"]`
- `V`: pilihan voting, `["nama", suara awal]`

Angka "Hari ke-", kas desa, dan "Hari 1 sampai ..." ditulis langsung di HTML, jadi ubah manual.

Mulai selalu dari `index.html` terbaru di repo ini. File lama tidak punya perbaikan untuk iPhone dan sentuhan HP.
Jangan ganti pembungkus `(function(){ ... })();` di script menjadi blok `{ }`: peta akan kosong di Safari iOS lama.

Konten ini hiburan dan simulasi desa fiksi, bukan akun resmi pemerintah desa.
