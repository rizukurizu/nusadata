# NusaData API

![Status](https://img.shields.io/badge/status-active%20development-10b981?style=flat-square)
![Runtime](https://img.shields.io/badge/node.js-%3E%3D20.x-0ea5e9?style=flat-square)
![Cost](https://img.shields.io/badge/hosting-Rp%200%20%2F%20Free%20Tier-14b8a6?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-334155?style=flat-square)

Repositori terbuka untuk mengumpulkan, menormalisasi, dan menyajikan **API Data Publik Indonesia** secara gratis, cepat, dan mandiri tanpa biaya server.

> **Catatan Penamaan:** Nama `nusadata` di dokumen ini dapat langsung diganti (Find & Replace) dengan nama repositori pilihan kamu (misalnya `sekolah-id-api` atau `opendata-id`).

---

## Latar Belakang

Banyak proyek pemula, aplikasi kampus, hingga startup tahap awal membutuhkan data referensi Indonesia (seperti daftar sekolah, NPSN, wilayah administratif, hingga kode pos) namun terkendala biaya langganan API, pembatasan fitur penting di balik paywall, atau ketidakstabilan sumber data mentah.

Proyek ini dibangun menggunakan **Arsitektur Hybrid Rp 0** agar pengembang dapat mengakses data melalui CDN statis super cepat sekaligus memiliki endpoint pencarian dinamis tanpa harus menyewa VPS atau membeli dataset berulang kali.

---

## Arsitektur Hybrid Rp 0

```text
[Sumber Data Terbuka Publik]
            |
            v
[Node.js Modular Scraper + Normalizer]  <-- Dijalankan lokal / GitHub Actions (Cron)
            |
            +---> [GitHub Pages + jsDelivr CDN]   --> Static JSON API (Dropdown Wilayah & Lookup NPSN)
            |
            +---> [GitHub Releases]               --> Full Dataset (.json.gz, .csv.gz, .sqlite.gz)
            |
            +---> [Cloudflare Workers + D1]       --> Dynamic REST API (/search, filter gabungan, pagination)
```

---

## Peta Modul & Status Pengerjaan

Pengerjaan dilakukan secara modular satu per satu agar setiap dataset terverifikasi dan bersih sebelum melangkah ke modul berikutnya.

| Modul | Cakupan Data | Status |
| :--- | :--- | :--- |
| **Modul 1: Sekolah Indonesia** | Seluruh satuan pendidikan (PAUD/TK, SD, SMP, SMA, SMK, SLB, MI, MTs, MA, PKBM), NPSN, status, jenjang, akreditasi, alamat, dan koordinat. | Sedang Dikerjakan |
| **Modul 2: Wilayah & Kode Pos** | Provinsi, Kabupaten/Kota, Kecamatan, Desa/Kelurahan beserta pemetaan silang kode Kemendagri, BPS, Dapodik, dan Kode Pos. | Direncanakan |
| **Modul 3: Batas Wilayah GeoJSON** | Poligon batas administratif yang sudah dioptimasi untuk Leaflet, Mapbox, dan PostGIS. | Direncanakan |
| **Modul 4: POI Indonesia** | Ekstraksi titik fasilitas umum Indonesia dari sumber terbuka Overture Maps. | Direncanakan |

---

## Rencana Endpoint API (v1)

### 1. Static JSON API (GitHub Pages / jsDelivr CDN)

Cocok untuk *cascading dropdown* dan pencarian cepat berdasarkan kode tanpa menyentuh kuota database.

```text
Base URL (GitHub Pages): https://rizuku-v2.github.io/nusadata/v1
Base URL (jsDelivr CDN): https://cdn.jsdelivr.net/gh/rizuku-v2/nusadata@main/v1
```

| Endpoint | Fungsi |
| :--- | :--- |
| `GET /meta.json` | Informasi versi skema, total data, dan waktu pembaruan terakhir |
| `GET /schools/provinces.json` | Daftar seluruh provinsi beserta kode wilayah |
| `GET /schools/regencies/{province_code}.json` | Daftar kabupaten/kota dalam satu provinsi |
| `GET /schools/districts/{regency_code}.json` | Daftar kecamatan dalam satu kabupaten/kota |
| `GET /schools/by-district/{district_code}.json` | Daftar sekolah lengkap dalam satu kecamatan |
| `GET /schools/npsn/{prefix_3_digit}.json` | Peta lookup cepat sekolah berdasarkan 3 digit awal NPSN |

### 2. Dynamic Search API (Cloudflare Workers + D1 - Tahap Lanjutan)

Cocok untuk pencarian nama bebas, filter kombinasi, dan pagination.

| Endpoint | Contoh Query |
| :--- | :--- |
| `GET /api/v1/schools` | `?province_code=32&regency_code=3276&grade=SMA&status=N&page=1` |
| `GET /api/v1/schools/search` | `?q=SMA+NEGERI+1+DEPOK&accreditation=A` |
| `GET /api/v1/schools/{npsn}` | Mengambil detail lengkap 1 sekolah berdasarkan NPSN |

---

## Standar Skema Data Sekolah

Setiap entri sekolah dinormalisasi agar penulisan huruf rapi (mempertahankan singkatan baku seperti `SDN`, `SMPN`, `SMAN`, `SMKN`, `SLB`, `MI`, `MTs`, `MA`) dan mudah diintegrasikan dengan sistem lain.

```json
{
  "npsn": "20229165",
  "name": "SMAN 1 Kota Depok",
  "grade": "SMA",
  "status": "N",
  "accreditation": "A",
  "address": "Jl. Nusantara Raya No. 317",
  "region": {
    "province_code": "020000",
    "province_name": "Jawa Barat",
    "regency_code": "026600",
    "regency_name": "Kota Depok",
    "district_code": "026601",
    "district_name": "Pancoran Mas"
  },
  "coordinates": {
    "lat": -6.394031,
    "lng": 106.812423
  },
  "updated_at": "2026-12-03T00:00:00Z"
}
```

---

## Rencana Struktur Direktori Workspace

```text
nusadata/
├── .github/
│   └── workflows/          # Otomasi cron scraper & deploy GitHub Pages
├── src/
│   ├── cli/                # Antarmuka CLI interaktif & argumen lintas OS
│   ├── core/               # HTTP client, rate limiter, logger, checkpoint
│   ├── scrapers/           # Modul scraper terpisah (schools, regions, dll)
│   ├── builders/           # Generator Static JSON shard, CSV, dan SQLite
│   └── utils/              # Normalizer Title Case & validator skema
├── data/
│   ├── raw/                # Output mentah .ndjson (di-ignore dari Git)
│   ├── state/              # File checkpoint resume (di-ignore dari Git)
│   └── dist/               # Output final siap publikasi
├── worker/                 # Source code Cloudflare Workers + D1 (Tahap 5)
├── package.json
└── README.md
```

---

## Prasyarat & Penggunaan Lokal

* **Node.js** versi `20.x` atau lebih baru
* **Git** (opsional untuk publikasi ke GitHub)
* Mendukung penuh **Windows, macOS, dan Linux**

### Instalasi

```bash
git clone https://github.com/rizuku-v2/nusadata.git
cd nusadata
npm install
```

### Menjalankan CLI Scraper (Segera Tersedia di Tahap 2-3)

Tool CLI dirancang mendukung dua mode agar nyaman dipakai di terminal lokal maupun otomatisasi CI/CD:

```bash
# Mode interaktif (dilengkapi navigasi mundur & batal aman di setiap langkah)
npm run cli

# Mode argumen langsung (cocok untuk otomasi / GitHub Actions)
npm run scrape:schools -- --region=026600 --concurrency=3 --resume
```

---

## Etika Scraping & Batasan Tanggung Jawab

1. Proyek ini adalah inisiatif independen komunitas dan **bukan API resmi** dari kementerian atau lembaga pemerintah mana pun.
2. Scraper menerapkan pembatasan kecepatan (*rate limiting*) secara ketat dan sistem *checkpoint* agar tidak membebani server sumber data publik.
3. Seluruh data berasal dari portal informasi publik terbuka (seperti data pendidikan Kemendikdasmen dan referensi wilayah publik). Akurasi data mengikuti pembaruan berkala dari sumber aslinya.

---

## Lisensi & Atribusi

Dirilis di bawah lisensi **MIT**. Bebas digunakan untuk proyek pribadi, akademik, UMKM, maupun startup.

Dikembangkan oleh **RizukiDesz** ([rizuku.my.id](https://www.rizuku.my.id/)).
