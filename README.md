# Malik — Website RWD (Responsive)

Ringkasan  
Situs portofolio sederhana dan responsif untuk Muhammad Malik Abdul Aziz. Menggunakan HTML, CSS (style.css) dan sedikit JavaScript untuk navigasi responsif, animasi progress, dan formulir kontak klien-side.

Struktur proyek
- index.html — Halaman utama (hero, about, skills)
- portofolio.html — Daftar proyek (tabel responsif)
- contact.html — Formulir kontak (klien-side)
- style.css — Semua gaya (responsif, navigasi, tabel, form)
- assets/ atau images/ — Gambar profil & proyek
- (opsional) javascript.js — skrip terpisah jika diperlukan

Menjalankan secara lokal (Windows)
1. Buka PowerShell atau Command Prompt di folder proyek:
   cd "C:\Users\....\....\....\Website RWD"
2. Jalankan server sederhana (rekomendasi untuk fitur file:// terbatas):
   - Jika Python terpasang:
     python -m http.server 8000
   - Buka di browser: http://localhost:8000

Atau cukup buka file index.html langsung di browser (double‑click), namun beberapa fitur (fetch/ajax atau modul) bekerja lebih baik lewat server.

Catatan pengembangan & best-practices
- Konsistensi URL: gunakan satu ejaan — "portofolio" atau "portfolio" — dan perbarui semua link.
- Ganti nama file gambar agar tanpa spasi (mis. assets/profile.png) dan tambahkan loading="lazy".
- Tambahkan validasi & endpoint server-side untuk form (atau layanan pihak ketiga: Formspree, EmailJS).
- Muat font eksternal secara eksplisit (Google Fonts / self-host) jika diperlukan.
- Tambahkan meta Open Graph / Twitter cards dan favicon untuk SEO/share.
- Tambahkan penangan keyboard (Escape) untuk menutup menu, dan periksa urutan fokus untuk aksesibilitas.

Perbaikan cepat yang direkomendasikan
- Pindahkan skrip inline ke javascript.js dan gunakan defer pada tag <script>.
- Tambahkan script kecil untuk meng-animate .progress berdasarkan atribut data-value.
- Kompres/optimalkan gambar (webp) dan minify CSS/JS sebelum deploy.

Lisensi
Konten proyek ini bebas dipakai untuk tujuan pribadi/portofolio. ITPLN.
