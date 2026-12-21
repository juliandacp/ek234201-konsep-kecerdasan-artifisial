# Blackout City

**Blackout City** merupakan *game* puzzle berbasis grid dan simulasi kelistrikan untuk satu pemain yang dibangun menggunakan **React**, **TypeScript**, dan **Tailwind CSS**. Pemain berperan sebagai operator jaringan listrik kota yang menempatkan generator dalam jumlah terbatas pada jaringan jalan, lalu mengaktifkan bangunan (rumah dan rumah sakit) untuk memulihkan listrik di kawasan yang padam. Permainan terdiri dari 10 level kampanye dengan peringkat hingga 3 bintang. Proyek ini juga dilengkapi **solver *Constraint Satisfaction Problem* (CSP)** berbasis Python yang berjalan langsung di *browser* melalui **Pyodide**.

## Anggota Tim

- Yahdilil Haq Sarifuddin (NRP: 5025251021)
- Julianda Caesar Prakoso (NRP: 5025251028)
- Hasan Mohammadi (NRP: 5025251037)
- Akhmad Fahmi (NRP: 5025251047)
- Wahid Badar Abiddin (NRP: 5025221025)

## Fitur

- **Sepuluh Level Kampanye**: Dari grid 4 × 4 hingga metropolis padat 8 × 8, dengan peringkat 1 hingga 3 bintang.
- **Tiga Fase Permainan**: Penempatan (mode siang), aktivasi (mode malam), serta simulasi dan hasil.
- **Pratinjau Penempatan**: Indikator valid atau tidak valid saat kursor diarahkan ke petak.
- **Aktivasi Otomatis dan Manual**: Jaringan dengan daya cukup menyala otomatis, sisanya diatur lewat anggaran *Zap*.
- **CSP Solver**: Lima algoritma pencarian berbasis Python yang berjalan di *browser* melalui Pyodide.
- **Zoom dan Pan Peta**: Memudahkan navigasi pada grid yang lebih besar.
- **Desain Responsif**: Tampilan menyesuaikan layar, dengan tema Siang/Malam.

## Cara Bermain

Setiap level terdiri dari tiga fase permainan:

- **Fase Penempatan (*Placement*, Mode Siang)**:
  - Pilih kartu generator pada bilah inventaris di bagian bawah layar.
  - Arahkan kursor ke petak: kerangka putus-putus menandakan penempatan valid, sedangkan tanda merah `✕` menandakan penempatan tidak valid (tumpang tindih dengan jalan, bangunan, atau pohon, atau menghubungkan beberapa jaringan jalan yang terpisah).
  - Klik petak rumput kosong yang bersebelahan dengan jaringan jalan untuk menempatkan generator. Klik generator yang sudah terpasang untuk mengembalikannya ke inventaris.
  - Pantau kapasitas pembangkitan dan kebutuhan listrik pada HUD di bagian atas.
  - Gunakan tombol zoom (`+`, `-`, `100%`) untuk mengatur tampilan peta yang lebih besar.
  - Tombol **CSP SOLVER** membuka jendela solver untuk mencari solusi dan membandingkan algoritma.
  - Klik **ACTIVATION →** untuk lanjut ke fase berikutnya.
- **Fase Aktivasi (*Activation*, Mode Malam)**:
  - Jaringan jalan yang total keluaran generatornya mencukupi kebutuhan akan menyalakan bangunannya secara otomatis.
  - Jika kapasitas terbatas, ketuk bangunan secara manual untuk mengatur distribusi listrik sesuai sisa anggaran *Zap*.
  - Pantau kriteria bintang pada sidebar (1 bintang: objektif, 2 dan 3 bintang: target skor).
  - Klik **SIMULATE ⚡** untuk menguji jaringan.
- **Fase Simulasi dan Hasil**: Sistem memeriksa objektif wajib, skor, dan ambang bintang. Setelah itu, pemain dapat memilih **LEVEL** (kembali ke pemilihan level), **ADJUST** (kembali ke fase aktivasi tanpa kehilangan generator), **NEXT** (level berikutnya), atau **RESET** pada HUD (mengosongkan semua penempatan).

### Bangunan

| Bangunan | Ukuran | Kebutuhan | Keluaran | Skor |
|----------|:------:|:---------:|:--------:|:----:|
| **House** | 1 × 1 | 2 ⚡ | 0 | 10 |
| **Hospital** | 2 × 2 | 6 ⚡ | 0 | 30 |
| **Generator** | 1 × 1 | 0 | 5 ⚡ | - |

## CSP Solver

Solver diimplementasikan secara murni (tanpa *library* solver eksternal) menggunakan **Python**. Solver dijalankan di *browser* melalui **Pyodide Web Worker** (`src/api/solverClient.ts` dan `public/pyodide-worker.js`), serta dapat dijalankan lewat CLI dan skrip *benchmark* (`backend/blackout_csp/`). Terdapat lima algoritma pencarian:

1. **Plain Backtracking** (`backtracking`): Penelusuran *depth-first* sistematis dengan penyaringan domain kandidat dan pemecahan simetri (pengurutan indeks kandidat menaik).
2. **Backtracking dengan MRV** (`mrv`): Pengurutan variabel dinamis yang memprioritaskan jaringan dengan sisa kandidat penempatan valid paling sedikit (*Minimum Remaining Values*).
3. **MRV + Forward Checking** (`mrv_forward_checking`): Menggabungkan MRV dengan pemeriksaan batasan ke depan untuk memangkas kandidat pada jaringan yang kebutuhan dayanya sudah terpenuhi.
4. **MRV + Node Consistency *k* = 1** (`mrv_nc`): Menerapkan konsistensi-1 dengan mengevaluasi batasan unary pada seluruh petak (batas *footprint*, kedekatan dengan jalan, dan tabrakan dengan rintangan) untuk membentuk domain valid sebelum pencarian.
5. **MRV + Arc Consistency *k* = 2 / AC-3** (`mrv_ac3`): Menerapkan konsistensi-2 melalui AC-3 dan *Maintaining Arc Consistency* (MAC) selama pencarian untuk memangkas nilai yang tidak memiliki pasangan kompatibel di antara generator tersisa.

### Verifikasi dan Benchmark

```bash
# Menjalankan pengujian unit solver Python
npm run test:python

# Menjalankan benchmark pada 10 level (menghasilkan benchmark_results.csv)
npm run benchmark:csp

# Menjalankan pemeriksa konsistensi (k=1 NC, k=2 AC-3, k=3 PC)
python backend/check_consistency.py
```

## Struktur Proyek

```text
ets/
├── backend/                   # Solver CSP Python, pemeriksa konsistensi, dan benchmark
│   ├── blackout_csp/          # Paket inti CSP (dipakai di Python dan Pyodide)
│   │   ├── bridge.py          # Jembatan JSON untuk Pyodide worker dan CLI
│   │   ├── connectivity.py    # Deteksi komponen jalan (BFS) dan graf jaringan
│   │   ├── consistency.py     # Konsistensi k=1 (Node), k=2 (Arc/AC-3), k=3 (Path)
│   │   ├── csp_types.py       # Dataclass dan definisi tipe
│   │   ├── domain.py          # Pembangkit kandidat penempatan dan penyaringan domain
│   │   ├── footprint.py       # Perhitungan footprint multi-petak dan tetangga batas
│   │   ├── models.py          # Model data (BuildingDefinition, Level, Coordinate)
│   │   ├── objectives.py      # Evaluasi objektif dan bintang
│   │   └── solver.py          # 5 algoritma CSP
│   ├── tests/                 # Unit test Python
│   ├── benchmark_csp.py       # Benchmark level 1-10
│   └── check_consistency.py   # Analisis konsistensi mandiri
├── docs/                      # Dokumentasi arsitektur
├── public/
│   ├── icons/                 # Ikon SVG game
│   ├── pyodide-worker.js      # Web Worker untuk menjalankan solver Python
│   └── favicon.svg
├── src/
│   ├── api/                   # solverClient.ts (klien Pyodide worker)
│   ├── assets/                # Logo, ikon, dan font
│   ├── components/            # Komponen game (grid, HUD, toolbar, modal CSP) dan layar
│   ├── data/                  # Definisi bangunan dan level kampanye (JSON)
│   ├── engine/                # Mesin game TypeScript murni (konektivitas, penempatan, simulasi)
│   ├── stores/                # Zustand store (gameStore.ts)
│   ├── styles/                # Variabel CSS dan tema Siang/Malam
│   └── types/                 # Interface TypeScript dan skema Zod
├── tests/                     # Test suite Vitest
├── .gitignore
├── .oxlintrc.json             # Konfigurasi linter oxlint
├── README.md
├── benchmark_results.csv      # Hasil benchmark algoritma CSP
├── blackout-city.md           # Spesifikasi game
├── index.html
├── package.json
├── package-lock.json
├── tsconfig.json
├── tsconfig.app.json
├── tsconfig.node.json
└── vite.config.ts
```

## Cara Menjalankan

Pastikan **Node.js** (v20+) dan **Python** (3.10+) sudah terpasang, kemudian kloning repositori dan pasang dependensi:

```bash
git clone https://github.com/juliandacp/ek234201-konsep-kecerdasan-artifisial/ets.git
cd ek234201-konsep-kecerdasan-artifisial/ets
npm install
```

Jalankan server pengembangan:

```bash
npm run dev
```

Kemudian buka `http://localhost:5173`.

Perintah lain yang tersedia:

```bash
npm test               # Pengujian TypeScript (Vitest)
npm run test:python    # Pengujian solver Python
npm run benchmark:csp  # Benchmark algoritma CSP
npm run typecheck      # Pemeriksaan tipe TypeScript
npm run lint           # Linter (oxlint)
npm run format         # Format kode (Prettier)
npm run build          # Build produksi
```