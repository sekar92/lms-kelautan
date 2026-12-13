---
name: layout-kelautanid-spec
description: Panduan resmi spesifikasi desain antarmuka, layout web, arsitektur visual, dan standar branding ekosistem Kelautan.ID untuk pengembangan berbagai aplikasi web terpadu.
---

# Panduan Standar Desain, Layout & Branding Kelautan.ID

Dokumen ini merupakan panduan acuan (*Single Source of Truth*) untuk desain antarmuka (*UI/UX*), tata letak web (*layout architecture*), palet warna, tipografi, dan implementasi kode frontend pada seluruh aplikasi web dalam ekosistem **Kelautan.ID**. 

Panduan ini disusun secara generik dan modular agar dapat diterapkan langsung pada berbagai jenis aplikasi web (Portal, Dashboard, Sistem Informasi, Aplikasi Riset, Tools Kelautan, Manajemen Data, dsb.) dengan identitas visual yang seragam, modern, dan profesional.

---

## 1. Identitas & Nomenklatur Ekosistem Kelautan.ID

### 1.1 Entitas & Nilai Brand
* **Nama Platform Induk**: `Kelautan.ID - Portal Maritim Indonesia`
* **Slogan / Tagline**: `Portal Informasi, Riset & Pembelajaran Maritim Terpadu Indonesia`
* **Inisiator & Pengembang**: `Budhi Agung Prasetyo, S.Pi., M.Si.`
* **Teks Hak Cipta Footer Resmi**:
  > `© 2026 Kelautan.ID - Portal Maritim Indonesia.`

### 1.2 Ekosistem Tautan Digital Terintegrasi
Seluruh aplikasi dalam jaringan Kelautan.ID dianjurkan menyertakan tautan pintasan atau informasi ke jaringan ekosistem resmi:
* **Portal Utama**: `https://kelautan.id`
* **Jurnal Ilmiah Maritim**: `https://journal.kelautan.id`
* **Pemendek Tautan Resmi**: `https://go.kelautan.id`
* **Email Dukungan Resmi**: `teknologikelautanid@gmail.com`

### 1.3 Karakter Visual Logo & Favicon
* **Filosofi Logo**: Perpaduan simbol gelombang samudra dinamis (*ocean wave*) dan elemen maritim terpadu dengan gradien warna biru samudra (*Ocean Cyan* ke *Maritime Blue*).
* **Format Berkas yang Direkomendasikan**:
  * Logo Aplikasi: Format Vektor `.svg` (prioritas) atau `.png` transparan resolusi tinggi (tinggi standar navbar: 32px - 36px).
  * Favicon: Format `.svg` atau `.ico` berukuran 32×32px / 64×64px.

---

## 2. Palet Warna & Token Desain (Design Tokens)

Sistem warna Kelautan.ID memadukan kedalaman laut abisal (*Abyssal Navy*), kewibawaan biru maritim profesional (*Maritime Blue*), aksen samudra tropis yang segar (*Oceanic Cyan*), dan kanvas netral yang bersih (*Slate Canvas*).

### 2.1 Palet Warna Utama (Core Maritime Palette)

| Kategori Token | Nama Token | Kode Warna (HEX) | Peran & Penggunaan Utama |
| :--- | :--- | :--- | :--- |
| **Abyssal Navy** | `abyssal-950` | `#060D18` | Footer utama, dark mode canvas, border kontras tinggi |
| | `abyssal-900` | `#0A192F` | Top Header, Sidebar navigasi utama, surface gelap |
| | `abyssal-800` | `#0F172A` | Border pembatas navigasi, hover state menu gelap |
| | `abyssal-700` | `#1E293B` | Elemen struktural sekunder, teks heading gelap |
| **Maritime Blue** | `maritime-900` | `#1E3A8A` | Latar gradien biru maritim |
| | `maritime-800` | `#1E40AF` | Hover state tombol primer, header modal |
| | `maritime-700` | `#1D4ED8` | **Warna Brand Primer**, tombol aksi utama, fokus input |
| | `maritime-600` | `#2563EB` | Aksen biru interaktif |
| | `maritime-500` | `#0284C7` | Transisi gradien & link aktif |
| **Oceanic Cyan** | `ocean` | `#06B6D4` | **Warna Aksen Khas**, badge aktif, garis indikator aktif |
| | `ocean-400` | `#38BDF8` | Teks gradien, highlight ikon, border cerah |
| | `ocean-500` | `#0EA5E9` | Border interaktif, radio & checkbox terpilih |
| | `ocean-cyan` | `#22D3EE` | Aksen neon cyan, indikator live status |
| **Kanvas Netral** | `slate-50` | `#F8FAFC` | **Latar Belakang Kanvas Utama Web** |
| | `slate-100` | `#F1F5F9` | Latar card ringan, header tabel, track scrollbar |
| | `slate-200` | `#E2E8F0` | Border standar kartu, pembatas tabel |
| | `slate-400` | `#94A3B8` | Placeholder, teks footer sekunder |
| | `slate-500` | `#64748B` | Teks keterangan sekunder, subtitle |
| | `slate-900` | `#0F172A` | Teks utama konten (*Body text*) |

### 2.2 Warna Semantik & Umpan Balik (Status Feedback)

| Status | Palet Tailwind | Nilai HEX | Arti & Penggunaan |
| :--- | :--- | :--- | :--- |
| **Sukses / Aktif** | `emerald-500` / `emerald-600` | `#10B981` / `#059669` | Operasi berhasil, status aktif, verifikasi sukses |
| **Peringatan** | `amber-500` / `amber-400` | `#F59E0B` / `#FBBF24` | Perhatian penting, mode pengujian, status pending |
| **Bahaya / Error** | `rose-500` / `rose-600` | `#F43F5E` / `#E11D48` | Gagal sistem, tombol hapus destruktif, alert error |
| **Informasi** | `sky-500` / `blue-600` | `#0284C7` / `#2563EB` | Panduan, tips, badge informasi umum |

### 2.3 Utilitas Gradien & Efek Kaca (Glassmorphism)

```css
/* Gradien Khas Samudra */
.bg-oceanic-gradient {
  background: linear-gradient(135deg, #0A192F 0%, #1E3A8A 50%, #0284C7 100%);
}

.bg-oceanic-card {
  background: linear-gradient(135deg, rgba(10, 25, 47, 0.95) 0%, rgba(30, 58, 138, 0.95) 100%);
}

.bg-maritime-header {
  background: linear-gradient(90deg, #0A192F 0%, #0F172A 40%, #1E3A8A 100%);
}

.text-gradient-ocean {
  background: linear-gradient(90deg, #38BDF8 0%, #22D3EE 100%);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  color: transparent;
}

/* Glassmorphism Surface */
.glass-panel {
  background: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid rgba(226, 232, 240, 0.8);
}

.glass-panel-dark {
  background: rgba(15, 23, 42, 0.8);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid rgba(56, 189, 248, 0.2);
}
```

---

## 3. Tipografi & Hirarki Teks

Sistem tipografi Kelautan.ID menggunakan 2 keluarga font Google Fonts yang dipadukan secara konsisten:

### 3.1 Heading & Display Font: **Outfit**
* **Font Family**: `'Outfit', sans-serif`
* **Karakter**: Geometris, kokoh, berwibawa, modern dengan pelacakan huruf rapat (`letter-spacing: -0.02em;`).
* **Ketebalan (Weight)**: SemiBold (600), Bold (700), ExtraBold (800).
* **Penggunaan**: Semua tag judul (`<h1>` sampai `<h4>`), nama brand aplikasi, angka statistik KPI, dan judul modal.

### 3.2 Body & Interface Font: **Plus Jakarta Sans**
* **Font Family**: `'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`
* **Karakter**: Keterbacaan amat tinggi (*high-legibility*) baik di layar resolusi tinggi maupun rendah, netral, elegan untuk paragraf panjang dan komponen UI.
* **Ketebalan (Weight)**: Regular (400), Medium (500), SemiBold (600).
* **Penggunaan**: Paragraf, label formulir, teks tabel data, tombol navigasi, keterangan bantuan, dan badge.

### 3.3 Monospace Font
* **Font Family**: `ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace`
* **Penggunaan**: Kode unik/ID sistem, koordinat geografis/kelautan, data numerik teknis, dan timestamp.

---

## 4. Arsitektur Layout Universal (Standard Web Layout)

Setiap aplikasi web Kelautan.ID mengadopsi arsitektur **2-Tier Navigation** yang responsif, rapi, dan memaksimalkan ruang kerja pengguna:

```text
┌────────────────────────────────────────────────────────────────────────┐
│ [TOP HEADER] (Tinggi h-16, bg-abyssal-900, sticky top-0, z-40)         │
│ [=] Logo Kelautan.ID   [Status/App Badge]       [Pintasan] [User/Aksi] │
├───────────────┬────────────────────────────────────────────────────────┤
│ [SIDEBAR]     │ [MAIN CONTENT CANVAS] (bg-slate-50, min-h-screen)       │
│ (Desktop: w-64│                                                        │
│ sticky;       │  • Breadcrumb & Page Header Titling                    │
│ Mobile:       │  • Kartu Metrik / Ringkasan / Alert                    │
│ Slide Drawer) │  • Konten Utama (Tabel / Form / Visualisasi / Grafik)  │
│               │                                                        │
│ • Menu 1      │                                                        │
│ • Menu 2      │                                                        │
│ • Menu 3      │                                                        │
│ • Pengaturan  ├────────────────────────────────────────────────────────┤
│               │ [GLOBAL FOOTER] (bg-abyssal-950, text-slate-400)       │
│               │ © 2026 Kelautan.ID - Portal Maritim Indonesia.         │
└───────────────┴────────────────────────────────────────────────────────┘
```

### 4.1 Top Header (`bg-abyssal-900`)
* **Spesifikasi**: Posisi menempel di atas (`sticky top-0 z-40`), tinggi tetap `h-16` (64px), latar belakang `bg-abyssal-900`, garis bawah `border-b border-slate-800`, bayangan halus `shadow-md`.
* **Elemen**:
  1. **Hamburger Button (Mobile)**: Tombol pemicu drawer menu samping pada layar kecil (`md:hidden`).
  2. **Brand Identifier**: Logo resmi + Nama Aplikasi (Font `Outfit`, bold, teks putih, hover `text-cyan-300`).
  3. **Pintasan Ekosistem**: Pill tautan cepat menuju Portal Utama `https://kelautan.id` dengan status dot hijau/cyan.
  4. **Right Actions / Profil Pengguna**: Avatar profil membulat dengan cincin border cyan halus, dropdown menu profil atau tombol aksi utama.

### 4.2 Sidebar Navigasi Responsif
* **Desktop (`md:block`)**: Lebar tetap `w-64`, menempel di sisi kiri di bawah header (`sticky top-16 h-[calc(100vh-4rem)]`), latar belakang gelap `bg-abyssal-900 border-r border-slate-800`.
* **Mobile Drawer (`md:hidden`)**: Drawer tersembunyi yang meluncur (*slide-in*) dari kiri dengan latar belakang gelap transparan (*backdrop blur*).
* **Indikator Menu Terpilih (*Active State*)**:
  * Garis vertikal warna cyan di tepi kiri (`border-l-4 border-cyan-400`).
  * Latar gradien halus: `bg-gradient-to-r from-cyan-950/80 to-blue-950/50`.
  * Teks bercahaya cyan: `text-cyan-300 font-semibold`.

### 4.3 Kanvas Konten Utama (*Main Content Canvas*)
* Latar belakang: `#F8FAFC` (`bg-slate-50`).
* Batas lebar standar: `max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-8`.
* Pembungkus kartu konten standar: `bg-white rounded-2xl border border-slate-200 shadow-sm p-6`.

### 4.4 Global Footer (`bg-abyssal-950`)
* Memiliki 4 kolom terstruktur:
  1. **Kolom Identitas**: Logo Kelautan.ID dan deskripsi ringkas visi portal/aplikasi.
  2. **Kolom Ekosistem**: Tautan ke Portal Utama, Journal Ilmiah, dan Pemendek Tautan.
  3. **Kolom Kontak & Dukungan**: Email resmi (`teknologikelautanid@gmail.com`) dan kontak pengembang.
  4. **Baris Copyright**: `© 2026 Kelautan.ID - Portal Maritim Indonesia.`

---

## 5. Pustaka Pola Komponen Standar (UI Component Library)

### 5.1 Tombol Aksi (Buttons)
Gunakan sudut membulat lebar `rounded-xl`, tipografi `font-bold` atau `font-semibold`, dan transisi warna yang halus.

```html
<!-- 1. Tombol Utama (Primary Maritime) -->
<button class="inline-flex items-center justify-center space-x-2 px-5 py-2.5 rounded-xl font-bold text-sm text-white bg-maritime-700 hover:bg-maritime-800 active:scale-95 shadow-md shadow-maritime-700/20 transition">
    <i data-lucide="check" class="w-4 h-4"></i>
    <span>Simpan Data</span>
</button>

<!-- 2. Tombol Aksen Samudra (Oceanic Cyan) -->
<button class="inline-flex items-center justify-center space-x-2 px-5 py-2.5 rounded-xl font-bold text-sm text-slate-950 bg-cyan-400 hover:bg-cyan-300 active:scale-95 shadow-md shadow-cyan-400/20 transition">
    <i data-lucide="compass" class="w-4 h-4"></i>
    <span>Jelajahi Portal</span>
</button>

<!-- 3. Tombol Sekunder / Batal (Slate Outline) -->
<button class="inline-flex items-center justify-center space-x-2 px-5 py-2.5 rounded-xl font-semibold text-sm text-slate-700 bg-white hover:bg-slate-50 border border-slate-300 shadow-xs transition">
    <span>Batal</span>
</button>

<!-- 4. Tombol Bahaya / Destruktif (Danger Rose) -->
<button class="inline-flex items-center justify-center space-x-2 px-5 py-2.5 rounded-xl font-bold text-sm text-white bg-rose-600 hover:bg-rose-700 active:scale-95 shadow-sm transition">
    <i data-lucide="trash-2" class="w-4 h-4"></i>
    <span>Hapus Data</span>
</button>
```

### 5.2 Kartu Banner Hero (*Hero Banner Card*)
Digunakan pada dashboard atau bagian atas halaman utama sebagai sambutan visual maritim:

```html
<div class="relative overflow-hidden rounded-3xl bg-oceanic-gradient text-white p-6 sm:p-8 shadow-xl">
    <!-- Ornamen Gelombang Samudra Dekoratif -->
    <div class="absolute -right-10 -bottom-10 w-72 h-72 rounded-full bg-cyan-500/10 blur-3xl pointer-events-none"></div>
    <div class="relative z-10 max-w-2xl space-y-3">
        <div class="inline-flex items-center space-x-2 px-3 py-1 rounded-full text-xs font-semibold bg-white/10 backdrop-blur-md border border-white/20 text-cyan-300">
            <span class="w-2 h-2 rounded-full bg-cyan-400 animate-pulse"></span>
            <span>Ekosistem Kelautan.ID</span>
        </div>
        <h1 class="text-2xl sm:text-3xl font-extrabold font-heading tracking-tight leading-tight">
            Selamat Datang di <span class="text-gradient-ocean">Portal Kelautan.ID</span>
        </h1>
        <p class="text-sm sm:text-base text-slate-200 leading-relaxed">
            Platform komprehensif riset, data, dan pemantauan maritim terpadu Indonesia.
        </p>
    </div>
</div>
```

### 5.3 Kartu Statistik & Metrik KPI
Untuk ringkasan data, statistik, dan metrik kuantitatif:

```html
<div class="p-5 rounded-2xl bg-white border border-slate-200/80 shadow-xs hover:shadow-md transition">
    <div class="flex items-center justify-between">
        <div>
            <p class="text-xs font-semibold tracking-wider text-slate-400 uppercase">Total Data Terindeks</p>
            <h3 class="text-2xl font-bold font-heading text-slate-900 mt-1">1,248</h3>
            <p class="text-xs text-emerald-600 font-medium mt-1 flex items-center space-x-1">
                <i data-lucide="trending-up" class="w-3.5 h-3.5"></i>
                <span>+12% bulan ini</span>
            </p>
        </div>
        <div class="w-12 h-12 rounded-xl bg-cyan-50 text-maritime-700 border border-cyan-100 flex items-center justify-center">
            <i data-lucide="database" class="w-6 h-6 text-maritime-700"></i>
        </div>
    </div>
</div>
```

### 5.4 Lencana & Badge Status (Pills & Badges)

```html
<!-- Sukses / Terverifikasi -->
<span class="inline-flex items-center space-x-1 px-2.5 py-0.5 rounded-full text-xs font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200">
    <span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>
    <span>Aktif</span>
</span>

<!-- Peringatan / Review -->
<span class="inline-flex items-center space-x-1 px-2.5 py-0.5 rounded-full text-xs font-semibold bg-amber-50 text-amber-700 border border-amber-200">
    <span class="w-1.5 h-1.5 rounded-full bg-amber-500"></span>
    <span>Dalam Tinjauan</span>
</span>

<!-- Bahaya / Nonaktif -->
<span class="inline-flex items-center space-x-1 px-2.5 py-0.5 rounded-full text-xs font-semibold bg-rose-50 text-rose-700 border border-rose-200">
    <span class="w-1.5 h-1.5 rounded-full bg-rose-500"></span>
    <span>Tidak Aktif</span>
</span>

<!-- Informasi Samudra -->
<span class="inline-flex items-center space-x-1 px-2.5 py-0.5 rounded-full text-xs font-semibold bg-cyan-50 text-cyan-800 border border-cyan-200">
    <span class="w-1.5 h-1.5 rounded-full bg-cyan-500"></span>
    <span>Kelautan.ID</span>
</span>
```

### 5.5 Formulir & Kontrol Masukan (Form Controls)
Input dirancang dengan fokus ring berwarna cyan cerah:

```html
<div>
    <label class="block text-xs font-bold text-slate-700 mb-1.5">Nama Stasiun Pengamatan</label>
    <input type="text" 
           placeholder="Contoh: Stasiun Oseanografi Banda" 
           class="w-full text-sm rounded-xl border-slate-300 focus:border-cyan-500 focus:ring-4 focus:ring-cyan-500/10 px-4 py-2.5 transition bg-white placeholder-slate-400">
</div>
```

### 5.6 Tabel Data Elegan (Data Table)

```html
<div class="overflow-hidden rounded-2xl border border-slate-200 bg-white shadow-xs">
    <div class="overflow-x-auto">
        <table class="w-full text-left text-xs text-slate-600">
            <thead class="bg-slate-50 border-b border-slate-200 text-slate-500 uppercase tracking-wider font-semibold">
                <tr>
                    <th class="px-6 py-3.5">ID Stasiun</th>
                    <th class="px-6 py-3.5">Nama Lokasi</th>
                    <th class="px-6 py-3.5">Koordinat</th>
                    <th class="px-6 py-3.5">Status</th>
                    <th class="px-6 py-3.5 text-right">Aksi</th>
                </tr>
            </thead>
            <tbody class="divide-y divide-slate-100">
                <tr class="hover:bg-slate-50/70 transition">
                    <td class="px-6 py-4 font-mono font-semibold text-slate-800">ST-001</td>
                    <td class="px-6 py-4 font-medium text-slate-900">Perairan Selat Tual</td>
                    <td class="px-6 py-4 font-mono text-slate-500">5°38'S, 132°44'E</td>
                    <td class="px-6 py-4">
                        <span class="px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200">Online</span>
                    </td>
                    <td class="px-6 py-4 text-right">
                        <button class="text-maritime-700 hover:text-cyan-600 font-semibold transition">Detail</button>
                    </td>
                </tr>
            </tbody>
        </table>
    </div>
</div>
```

---

## 6. Template Siap Pakai (*Starter Boilerplate*)

Template HTML5 berikut dapat langsung digunakan sebagai kerangka awal proyek baru berstandar Kelautan.ID:

```html
<!DOCTYPE html>
<html lang="id" class="h-full bg-slate-50">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dashboard Aplikasi — Kelautan.ID</title>

    <!-- Google Fonts: Outfit & Plus Jakarta Sans -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@500;600;700;800&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">

    <!-- Tailwind CSS (Konfigurasi Resmi Kelautan.ID) -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        abyssal: {
                            950: '#060D18',
                            900: '#0A192F',
                            800: '#0F172A',
                            700: '#1E293B',
                        },
                        maritime: {
                            900: '#1E3A8A',
                            800: '#1E40AF',
                            700: '#1D4ED8',
                            600: '#2563EB',
                            500: '#0284C7',
                        },
                        ocean: {
                            400: '#38BDF8',
                            500: '#0EA5E9',
                            DEFAULT: '#06B6D4',
                            cyan: '#22D3EE',
                        },
                    },
                    fontFamily: {
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                        heading: ['"Outfit"', 'sans-serif'],
                    }
                }
            }
        }
    </script>

    <!-- Ikon Lucide -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <style>
        h1, h2, h3, h4, .font-heading {
            font-family: 'Outfit', sans-serif;
            letter-spacing: -0.02em;
        }
        .bg-oceanic-gradient {
            background: linear-gradient(135deg, #0A192F 0%, #1E3A8A 50%, #0284C7 100%);
        }
        .text-gradient-ocean {
            background: linear-gradient(90deg, #38BDF8 0%, #22D3EE 100%);
            -webkit-background-clip: text;
            background-clip: text;
            -webkit-text-fill-color: transparent;
        }
    </style>
</head>
<body class="flex flex-col min-h-screen bg-slate-50 text-slate-800 antialiased">

    <!-- 1. TOP HEADER -->
    <header class="sticky top-0 z-40 bg-abyssal-900 border-b border-slate-800 text-white shadow-md">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16">
                <!-- Brand Logo & Name -->
                <div class="flex items-center space-x-3">
                    <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-cyan-400 to-maritime-700 flex items-center justify-center text-white shadow">
                        <i data-lucide="waves" class="w-5 h-5 text-white"></i>
                    </div>
                    <span class="font-bold text-white text-base font-heading">
                        Kelautan<span class="text-cyan-400">.ID</span>
                    </span>
                </div>

                <!-- Ekosistem Quick Link -->
                <div class="hidden sm:flex items-center space-x-2">
                    <a href="https://kelautan.id" target="_blank" rel="noopener noreferrer" 
                       class="inline-flex items-center space-x-1.5 px-3 py-1 rounded-full text-xs font-medium text-cyan-300 bg-cyan-950/50 hover:bg-cyan-900/70 border border-cyan-700/40 transition">
                        <span class="w-1.5 h-1.5 rounded-full bg-cyan-400"></span>
                        <span>Portal Maritim Utama</span>
                        <i data-lucide="arrow-up-right" class="w-3 h-3 text-cyan-400"></i>
                    </a>
                </div>
            </div>
        </div>
    </header>

    <!-- 2. KONTEN UTAMA -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-8 space-y-6">
        <!-- Hero Section -->
        <div class="relative overflow-hidden rounded-3xl bg-oceanic-gradient text-white p-6 sm:p-8 shadow-xl">
            <h1 class="text-2xl sm:text-3xl font-extrabold font-heading">
                Aplikasi Berstandar <span class="text-gradient-ocean">Kelautan.ID</span>
            </h1>
            <p class="text-sm text-slate-200 mt-2 max-w-xl">
                Gunakan template ini untuk membangun modul atau aplikasi baru dengan gaya visual maritim terpadu.
            </p>
        </div>
    </main>

    <!-- 3. GLOBAL FOOTER -->
    <footer class="mt-auto bg-abyssal-950 text-slate-400 border-t border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
            <div class="flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
                <p>© 2026 Kelautan.ID - Portal Maritim Indonesia.</p>
                <div class="flex space-x-4">
                    <a href="https://kelautan.id" class="hover:text-cyan-400 transition">Portal Utama</a>
                    <a href="https://journal.kelautan.id" class="hover:text-cyan-400 transition">Jurnal</a>
                    <a href="https://go.kelautan.id" class="hover:text-cyan-400 transition">Pemendek Link</a>
                </div>
            </div>
        </div>
    </footer>

    <script>
        // Inisialisasi ikon Lucide
        lucide.createIcons();
    </script>
</body>
</html>
```

---

## 7. Checklist Kepatuhan Standar (*Design Quality Checklist*)

Sebelum merilis antarmuka aplikasi baru di jaringan Kelautan.ID, pastikan memeriksa poin-poin berikut:
- [ ] **Warna Latar Header & Footer**: Menggunakan `bg-abyssal-900` untuk header dan `bg-abyssal-950` untuk footer.
- [ ] **Warna Latar Kanvas**: Menggunakan `#F8FAFC` (`bg-slate-50`), bukan warna putih murni polos (`#FFFFFF`).
- [ ] **Tipografi**: Judul menggunakan `'Outfit'` dan teks isi menggunakan `'Plus Jakarta Sans'`.
- [ ] **Tombol Primer**: Menggunakan kelas `bg-maritime-700 hover:bg-maritime-800` dengan radius `rounded-xl`.
- [ ] **Aksen Aktif**: Menggunakan palet `cyan-400` / `cyan-300` / `ocean` untuk badge, link aktif, atau fokus.
- [ ] **Ikon**: Menggunakan Lucide Icons dengan inisialisasi `lucide.createIcons()`.
- [ ] **Hak Cipta**: Memuat teks hak cipta resmi: `© 2026 Kelautan.ID - Portal Maritim Indonesia.`
