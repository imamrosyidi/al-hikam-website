# **Sitemap Website Pesantren Mahasiswa Al-Hikam Malang**

```
/
├── /about
│    ├── /about
│    ├── /about/motto
│    ├── /about/fasilities
│    └── /about/structure
├── /activities
│    └── /activities/gallery
├── /units
│    ├── /units/bdkm-al-ghazali
│    ├── /units/staima
│    ├── /units/alhikam-digital-printing
│    ├── /units/printing
│    └── /units/koperasi
├── /pengajian-umum (weekly schedule)
├── /articles
│    └── /articles/[slug]
├── /contact
└── /pendaftaran (seasonal)
```

---

## `/` — **Landing Page (Beranda)**

| Section                         | Deskripsi                                                           |
| ------------------------------- | ------------------------------------------------------------------- |
| **Navbar**                      | Logo, menu utama, switch bahasa, tombol pendaftaran (jika aktif)    |
| **Hero Section**                | Foto pesantren, tagline utama, tombol CTA, dan banner pendaftaran   |
| **About Summary**               | Deskripsi singkat sejarah & visi misi Al-Hikam                      |
| **Tiga Motto**                  | Amaliah Agama - Prestasi Ilmiah -Kesiapan Hidup                     |
| **Unit & Lembaga**              | 4 kartu unit utama: BDKM, STAIMA, Digital Printing, Koperasi Santri |
| **Berita Terbaru**              | 1 pinned news + 3 berita terbaru                                    |
| **Galeri Kegiatan**             | Carousel/grid foto kegiatan santri                                  |
| **Testimoni Alumni (opsional)** | Kutipan alumni / tokoh                                              |
| **Footer**                      | Alamat, kontak, media sosial, link cepat, switch bahasa             |

---

## `/about` — **Tentang Al-Hikam**

| Section              | Deskripsi                                      |
| -------------------- | ---------------------------------------------- |
| **Profil & Sejarah** | Latar belakang berdiri oleh KH. Hasyim Muzadi  |
| **Nilai & Motto**    | Penjelasan detail Dzikir – Fikir – Amal Sholeh |
| **Dokumentasi**      | Foto & video sejarah pesantren                 |

**Subpages:**
| Path | Isi Utama |
| --------------------- | --------------------------------------------- |
| **Visi & Misi** | Tujuan pembinaan mahasiswa & arah pengembangan pesantren |
| **Pengasuh & Struktur** | Profil pengasuh, ustaz, dan organisasi santri |
| **Fasilitas & Lingkungan** | Asrama, masjid, aula, ruang belajar, taman |
| **Mars & Hymne** | Lirik mars dan hymne Al-Hikam |
| **Makna Lambang** | Lirik mars dan hymne Al-Hikam |

---

## `/units` — **Unit & Lembaga**

| Section               | Deskripsi                                         |
| --------------------- | ------------------------------------------------- |
| **Daftar Unit**       | Grid kartu seluruh lembaga/unit di bawah Al-Hikam |
| **Deskripsi Singkat** | Nama unit, logo, dan ringkasan fungsi             |
| **CTA Link**          | Tombol “Lihat Detail” ke `/units/[slug]`          |

**Subpages:**

| Path                              | Isi Utama                                                  |
| --------------------------------- | ---------------------------------------------------------- |
| `/units/bdkm-al-ghazali`          | Profil, visi, program dakwah, jadwal kegiatan              |
| `/units/staima`                   | Info kampus, program studi, link eksternal ke situs STAIMA |
| `/units/alhikam-digital-printing` | Portofolio, layanan percetakan & desain                    |
| `/units/koperasi`                 | Program ekonomi santri & galeri kegiatan usaha             |

---

## `/activities` — **Kegiatan**

| Section             | Contoh                                                  |
| ------------------- | ------------------------------------------------------- |
| **Nama Kegiatan 1** | Shalat berjamaah, ngaji pagi, diniyah                   |
| **Nama Kegiatan 2** | Kajian kitab, diskusi, olahraga, sosial, diskusi ilmiah |
| **Nama Kegiatan 3** | Bakti masyarakat, santunan, kolaborasi kampus           |
| **Galeri**          | ...                                                     |

---

## `/pengajian-umum` — **Jadwal Pengajian Umum**

| Section                 | Deskripsi                                     |
| ----------------------- | --------------------------------------------- |
| **Pengajian Mingguan**  | Hari, waktu, pemateri, lokasi                 |
| **Poster**              | Gambar flyer, link YouTube atau livestream    |
| **Informasi Streaming** | Redirect ke platform streaming (Al Hikam TV ) |

---

## `/articles` — **Berita**

| Section                 | Deskripsi                                     |
| ----------------------- | --------------------------------------------- |
| **Pinned articles**     | Berita unggulan seperti haul atau pendaftaran |
| **List Berita Terbaru** | Grid/list berita dengan thumbnail & tanggal   |
| **Kategori (opsional)** | Filter: Kegiatan, Pengumuman, Artikel         |
| **Pagination**          | Navigasi antar halaman berita                 |

**Subpage:**

- `/articles/[slug]` → detail berita (judul, isi, tanggal, foto, related news)

---

## `/contact` — **Kontak**

| Section                       | Deskripsi                                |
| ----------------------------- | ---------------------------------------- |
| **Informasi Kontak**          | Nomor, email, jam operasional            |
| **Alamat & Peta**             | Google Maps embed lokasi pesantren       |
| **Formulir Pesan (opsional)** | Form sederhana kirim pertanyaan ke admin |

---

## `/pendaftaran` — **Pendaftaran Santri Baru (Seasonal)**

| Section                    | Deskripsi                                        |
| -------------------------- | ------------------------------------------------ |
| **Pengumuman Periode**     | Info buka & tutup pendaftaran                    |
| **Persyaratan**            | Dokumen & kriteria calon santri                  |
| **Prosedur**               | Langkah-langkah dan jadwal seleksi               |
| **Formulir / Link Daftar** | Google Form / portal pendaftaran                 |
| **FAQ**                    | Pertanyaan umum                                  |
| **Status Nonaktif**        | Pesan “Pendaftaran belum dibuka” saat off-season |

---

# 🧩 **Ringkasan Semua Section (Keseluruhan Website)**

| Kategori                    | Section                                                   |
| --------------------------- | --------------------------------------------------------- |
| **Identitas Utama**         | Navbar, Hero, Footer                                      |
| **Profil Pesantren**        | About Summary, Profil & Sejarah, Visi Misi, Nilai & Motto |
| **Kegiatan & Dakwah**       | Jadwal Pengajian, Kegiatan Santri, Kegiatan Sosial, Event |
| **Organisasi Internal**     | Unit & Lembaga (BDKM, STAIMA, Printing, Koperasi)         |
| **Informasi Publik**        | Berita, Pinned News, Pengumuman                           |
| **Visual & Dokumentasi**    | Galeri, Poster, Video                                     |
| **Relasi & Testimoni**      | Alumni Testimony, Kontak, Media Sosial                    |
| **Administrasi (Seasonal)** | Pendaftaran Santri Baru                                   |

---

---

# Tech Stack

- Next.js (React framework)
- Tailwind CSS (Styling)
- MUI (Component library)
- Zustand (State management)
- PostgreSQL (Database)
- Golang (Backend services)

- Cloudflare Pages (Hosting) - paid
- Cloudflare Workers (Backend) - paid
- Cloudflare R2 (Storage) - paid
