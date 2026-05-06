# PRD

House Sketcher App
1. 📌 Overview

House Sketcher adalah aplikasi mobile berbasis Flutter yang memungkinkan pengguna untuk:

Menjelajahi gambar desain rumah
Mengunggah gambar dengan caption
Melihat detail gambar
Berinteraksi (like, save, comment, share)
Mengelola profil pribadi

Aplikasi ini berfungsi sebagai platform inspirasi desain rumah sederhana.

2. 🎯 Tujuan Produk
Tujuan Utama:
Menyediakan galeri visual desain rumah
Memberikan pengalaman browsing seperti Pinterest
Simulasi social media (upload, like, save, profile)
Tujuan Pembelajaran:
Memahami navigasi Flutter
Mengelola state sederhana
Menggunakan assets lokal
Simulasi UX aplikasi sosial
3. 👥 Target User
Mahasiswa / pelajar
Pemula Flutter
Pengguna yang mencari inspirasi desain rumah
Developer yang belajar UI/UX mobile
4. 🧩 Fitur Utama
4.1 🏠 Home Page

Fungsi:

Menampilkan daftar gambar (grid masonry)
Navigasi ke detail gambar

Behavior:

Scroll vertikal
2 kolom (Pinterest-style)
Klik gambar → masuk Detail Page
4.2 🔍 Search Bar

Fungsi:

Mencari gambar berdasarkan keyword

Behavior:

Input text
Filter list gambar secara real-time
4.3 ➕ Add Page

Fungsi:

Memilih gambar dari assets

Behavior:

Grid 3 kolom
Klik gambar → ke Upload Page
4.4 ⬆️ Upload Page

Fungsi:

Menambahkan caption sebelum upload

Behavior:

Preview gambar (full, tidak terpotong)
Input caption
Tombol upload → kembali ke Home
4.5 🔍 Detail Page

Fungsi:

Menampilkan gambar secara penuh
Interaksi sosial

Fitur:

❤️ Like (toggle)
💬 Comment (buka halaman baru)
🔗 Share (snackbar "Link copied")
💾 Save (toggle)
👤 Klik uploader → ke Profile

Behavior:

Gambar full width (fitWidth)
"Gambar lainnya" → masonry grid
Klik gambar lain → reload detail
4.6 💬 Comment Page

Fungsi:

Menampilkan daftar komentar

Behavior:

List sederhana
(Future: tambah komentar)
4.7 👤 Profile Page

Fungsi:

Menampilkan data user
Menampilkan postingan

Fitur:

Foto profil
Nama, username, bio
Followers / Following
Tab:
Grid (post)
Favorite
Saved

Behavior:

Grid 3 kolom
Gambar random dari assets
Klik gambar → Detail Page
4.8 ✏️ Edit Profile

Fungsi:

Mengubah data user

Field:

Nama
Username
Bio
Foto profil (dari assets/profile)

Behavior:

Pilih foto dari list
Save → kembali ke Profile + update state
4.9 🧭 Bottom Navigation

Menu:

Home
Add
Profile

Behavior:

Home/Profile → pushReplacement (no back stack)
Add → push (bisa kembali)
5. 🧠 User Flow
Flow 1: Browse

Home → Klik gambar → Detail → Lihat lainnya → Detail lain

Flow 2: Upload

Home → Add → Pilih gambar → Upload → Home

Flow 3: Profile Edit

Profile → Klik avatar → Edit → Save → Profile updated

Flow 4: Social Interaction

Detail → Like / Save / Comment / Share

6. ⚙️ Teknologi
Flutter (UI Framework)
Dart (Language)
Assets lokal (image storage)
Package:
flutter_staggered_grid_view
7. 📁 Struktur Asset
assets/
├── house1.jpeg
├── house2.jpeg
├── house3.jpeg
├── houses.jpeg
└── profile/
    ├── profile.jpg
    ├── gojo.jpeg
    ├── higu.jpeg
    ├── mini.jpeg
    ├── person.jpeg
    └── rabbit.jpeg
8. ⚠️ Limitasi Saat Ini
Tidak ada database (semua statis)
State tidak persistent (reset saat restart)
Upload hanya simulasi
Comment tidak bisa ditambah (read-only)
9. 🚀 Future Improvement
Integrasi database (Firebase / Supabase)
Real upload image (camera/gallery)
Authentication (login/register)
Persistent state (local storage)
Real-time comments
Search berbasis metadata
Like & save tersimpan per user
10. 🎨 UX Principles
Simple & clean
Visual-first (image dominant)
Smooth navigation
Minimal text
11. ✅ Success Metrics (untuk versi real)
User engagement (klik detail)
Jumlah upload
Like & save rate
Session duration
