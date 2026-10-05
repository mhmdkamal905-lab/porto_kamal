# Personal Portfolio — Muh. Kamal

Website portfolio personal dengan gaya modern seperti referensi screenshot:
- Responsive desktop/tablet/mobile
- Hero section dengan visual profile
- About Me
- Skills
- Selected Projects
- Journey/Experience
- Contact form demo
- Animasi reveal saat scroll
- Progress bar
- Mobile navigation
- Tanpa framework backend, cukup HTML + CSS + JavaScript

## Cara menjalankan

### XAMPP
1. Extract folder `jk_portfolio_personal`.
2. Pindahkan ke:
   `C:\xampp\htdocs\jk_portfolio_personal`
3. Buka:
   `http://localhost/jk_portfolio_personal/`

### VS Code
Bisa langsung dibuka menggunakan Live Server.

## Yang perlu diganti

Edit `index.html`:
- Email
- Link GitHub
- Link LinkedIn
- Deskripsi personal
- Nama project
- Isi pendidikan/perjalanan

Untuk foto:
1. Masukkan foto pribadi ke `assets/profile.jpg`.
2. Cari bagian `.profile-photo` di `index.html`.
3. Ganti blok `initial-avatar` dengan:
   `<img src="assets/profile.jpg" alt="Muh. Kamal">`

## Catatan
Form kontak saat ini masih demo/front-end. Untuk pengiriman pesan nyata, hubungkan ke PHP + MySQL, PHPMailer, atau layanan email/API.
