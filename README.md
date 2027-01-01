# SaintekFood (Sizzling Duo) 🍢🍫

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-4%2F5-7952B3?logo=bootstrap&logoColor=white)](https://getbootstrap.com)
[![JavaScript](https://img.shields.io/badge/JavaScript-jQuery-F7DF1E?logo=javascript&logoColor=black)](https://jquery.com)

## Tentang

**SaintekFood (Sizzling Duo)** adalah website promosi dan pemesanan sederhana untuk menu **Sate Taichan** dan **Sate Buah Coklat**. Projek ini dibuat sebagai kolaborasi kelas **XII RPL x XII IPS 3** di SMK Saintek Prestasi Prima.

Website ini menampilkan informasi menu, harga, testimoni pelanggan, serta form pemesanan yang langsung merangkai pesan ke WhatsApp — sehingga pelanggan bisa order dengan cepat tanpa backend.

## Fitur

| Fitur | Deskripsi |
| --- | --- |
| **Landing Page / Hero Slider** | Halaman utama dengan carousel pengenalan brand "Sizzling Duo" dan identitas kelas. |
| **Katalog Menu + Filter** | Daftar menu dengan filter kategori (Sate Buah / Sate Taichan) menggunakan Isotope. |
| **Form Pemesanan WhatsApp** | Input nama, jumlah pesanan, dan metode pembayaran otomatis dirangkai menjadi pesan WhatsApp (`wa.me`). |
| **Pilihan Metode Pembayaran** | Mendukung pilihan GoPay, Dana, dan ShopeePay pada form order. |
| **Testimoni Pelanggan** | Carousel testimoni menggunakan Owl Carousel. |
| **Halaman Tim Kreator** | Halaman `weare.html` yang menampilkan anggota tim pembuat proyek. |
| **Desain Responsif** | Layout berbasis Bootstrap yang nyaman dibuka di desktop maupun mobile. |

## Tampilan

**Halaman utama:**
![Halaman utama](screenshots/home.png)

**Menu:**
![Menu](screenshots/menu.png)

**Tentang:**
![Tentang](screenshots/about.png)

**Pemesanan:**
![Pemesanan](screenshots/order.png)

**Tim kreator:**
![Tim kreator](screenshots/team.png)

## Menu

| Menu | Keterangan | Harga |
| --- | --- | ---: |
| **Sate Taichan** | 6 tusuk sate + lontong dan sambal | Rp 15.000 |
| **Sate Buah Coklat** | Buah-buahan segar dengan lelehan coklat | Rp 3.000 |

## Tech Stack

- **Frontend:** HTML5, CSS3, JavaScript
- **UI Framework:** Bootstrap 4/5, Font Awesome
- **Library:** jQuery, Owl Carousel 2, Isotope, Nice Select
- **Integrasi:** WhatsApp Click-to-Chat API (pemesanan)

## Struktur Proyek

```text
SaintekFood/
├── index.html      # Halaman utama (hero, menu, about, order, testimoni)
├── menu.html       # Halaman daftar menu
├── about.html      # Halaman tentang produk
├── book.html       # Halaman pemesanan / kontak
├── weare.html      # Halaman tim kreator
├── css/            # Style (Bootstrap, custom style, responsive)
├── js/             # Script (jQuery, Bootstrap, custom.js)
├── images/         # Aset gambar produk & tim
├── fonts/          # Font
└── screenshots/    # Screenshot untuk dokumentasi README
```

## Menjalankan Lokal

Prasyarat: browser modern (Chrome/Edge/Firefox). Tidak perlu instalasi dependency.

```bash
git clone https://github.com/Syakigrodan/SaintekFood.git
cd SaintekFood
```

Buka `index.html` langsung di browser, atau jalankan local server (opsional):

```bash
python -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Catatan

- Pemesanan diarahkan ke WhatsApp melalui link `wa.me` dengan pesan yang dibuat otomatis dari form.
- Proyek ini dibuat untuk keperluan pembelajaran/produk kolaborasi kelas di SMK Saintek Prestasi Prima.

## Tim

Dibuat oleh tim **XII RPL x XII IPS 3 (ERPEELWANTUTRI)**.  
Detail anggota tim bisa dilihat di halaman [`weare.html`](weare.html).

## Lisensi

Dibuat untuk keperluan pembelajaran dan portofolio. Aset gambar dan pustaka pihak ketiga mengikuti lisensi masing-masing.
