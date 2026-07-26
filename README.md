# Sistem Semakan Penghantaran Tugasan Murid

Aplikasi web ringkas untuk guru merekod penghantaran buku kerja atau tugasan murid, mengira mata terkumpul, dan memaparkan dashboard rekod untuk analisis serta cetakan.

## Fungsi Utama

- Dropdown kelas dan nama murid diambil daripada Google Sheet.
- Dropdown subjek diambil daripada Google Sheet.
- Rekod penghantaran murid:
  - Hantar + Lengkap: 3 mata
  - Hantar + Tidak Lengkap: 1 mata
  - Tidak Hantar + Tidak Hadir: 0 mata
  - Tidak Hantar + Tiada Sebab: -2 mata
- Dashboard rekod dengan tapisan kelas, subjek, julat tarikh dan nama tugasan.
- Kolum tarikh dinamik berdasarkan rekod.
- Fungsi cetak laporan dashboard.
- Simpan dan baca semula rekod melalui Google Apps Script.

## Struktur Fail

```text
.
├── index.html
├── README.md
└── apps-script
    └── Code.gs
```

## Konfigurasi Semasa

```js
const SHEET_ID = "1y15b7Q02m0BtBq8kvjDmfRfOASfBuC-yduN_GDhwsgk";
const APPS_SCRIPT_URL = "https://script.google.com/macros/s/AKfycbwkIGFjX-JsqKdv9nARWR8CedZ4XauOjvygE_nXgZhBsYfJmWBWjZwDH_0RPQZfEM4hPQ/exec";
const STUDENT_SHEET_URL = "https://docs.google.com/spreadsheets/d/e/2PACX-1vTNOHbZZzg8d7TTfCKvf7cPjNXdirotj61_bT4u30RRgogIBplDCPCNwVTEUh49tVTRlYqaWobpEjWf/pub?gid=0&single=true&output=csv";
const SUBJECT_SHEET_URL = "https://docs.google.com/spreadsheets/d/e/2PACX-1vTNOHbZZzg8d7TTfCKvf7cPjNXdirotj61_bT4u30RRgogIBplDCPCNwVTEUh49tVTRlYqaWobpEjWf/pub?gid=2122786713&single=true&output=csv";
```

## Cara Publish Di GitHub Pages

1. Upload/replace fail `index.html`, `README.md`, dan folder `apps-script/Code.gs` ke repository GitHub.
2. Pergi ke `Settings > Pages`.
3. Pada bahagian `Build and deployment`, pilih:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
4. Klik `Save`.
5. Tunggu GitHub Pages update dan refresh laman web.

## Cara Setup Google Apps Script

1. Buka Google Sheet utama.
2. Pergi ke `Extensions > Apps Script`.
3. Padam kod sedia ada dan tampal kandungan daripada `apps-script/Code.gs`.
4. Klik `Save`.
5. Pergi ke `Deploy > Manage deployments`.
6. Klik `Edit`, pilih `New version`, kemudian `Deploy`.
7. Tetapan Web App:
   - Execute as: `Me`
   - Who has access: `Anyone`
8. Pastikan URL Web App yang digunakan ialah:

```text
https://script.google.com/macros/s/AKfycbwC8qXy1eMTR_nXNYinqXJ1azTATRa3k_4z-eA57YUaMN5CCHpRXYNUhQbhhFQbpQE2Eg/exec
```

## Google Sheet Sumber Dropdown

Data kelas dan nama murid perlu berada dalam format:

```text
KELAS, NAMA MURID
```

Data subjek perlu berada dalam format:

```text
BIL, SUBJEK
```

## Nota Penting

- Selepas mengubah `Code.gs`, deploy Apps Script sebagai versi baharu.
- Jika dashboard tidak memaparkan data terkini, refresh laman web.
- Pastikan Google Sheet sumber dropdown telah dipublish sebagai CSV.
