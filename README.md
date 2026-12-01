# FIELDVERSE: Farm Tycoon Simulator

**BUILD. AUTOMATE. EXPAND.**

FIELDVERSE adalah game farming tycoon 3D isometrik yang berjalan di browser. Kamu memulai dengan lahan kecil, dua petak tanah, dan modal terbatas, lalu membangun perusahaan pertanian modern yang otomatis dan tersebar di sembilan wilayah.

Teknologi: HTML5, CSS3, JavaScript (ES Modules), Three.js 0.160 (WebGL), LocalStorage, dan Web Audio API. Tidak membutuhkan Unity, Unreal, atau compiler apa pun.

---

## 1. Cara mengekstrak ZIP

1. Unduh `FIELDVERSE_FINAL_PROJECT.zip`.
2. Klik kanan file tersebut lalu pilih **Extract All…** (Windows), atau klik dua kali (macOS). Di Linux: `unzip FIELDVERSE_FINAL_PROJECT.zip`.
3. Hasilnya adalah folder `FIELDVERSE/` yang berisi `index.html`, `package.json`, folder `src/`, dan lainnya.

## 2. Cara membuka project di VS Code

1. Buka VS Code.
2. Pilih **File → Open Folder…** lalu pilih folder `FIELDVERSE` (folder yang berisi `index.html`, bukan folder induknya).
3. VS Code akan menyarankan ekstensi **Live Server** (disarankan lewat `.vscode/extensions.json`). Klik **Install** bila muncul.

## 3. Cara memasang dependency

Langkah ini **tidak wajib** untuk bermain. Three.js sudah disertakan di `src/vendor/three.module.min.js`, sehingga game bisa langsung dijalankan dengan Live Server tanpa internet.

Jika ingin memakai perintah npm (server alternatif dan pengujian otomatis), pasang [Node.js](https://nodejs.org) versi 18 atau lebih baru, lalu di terminal VS Code (**Terminal → New Terminal**) jalankan:

```bash
npm install
```

Perintah ini memasang `three` (0.160.0) dan `http-server` (dev). Untuk menyalin ulang Three.js dari `node_modules` ke `src/vendor`, jalankan `npm run vendor`.

## 4. Cara menjalankan Live Server

1. Pastikan ekstensi **Live Server** (Ritwick Dey) sudah terpasang.
2. Di panel Explorer VS Code, klik kanan `index.html` → **Open with Live Server**.
   Bisa juga klik tombol **Go Live** di pojok kanan bawah VS Code.
3. Browser akan terbuka di `http://127.0.0.1:5500/index.html`.

> **Penting:** jangan membuka `index.html` dengan klik dua kali (alamat `file://`). Browser memblokir ES Modules dari `file://`, sehingga layar akan berhenti di "Menyiapkan ladang…". Selalu gunakan server lokal.

## 5. Cara menjalankan game

Pilih salah satu cara berikut:

- **Live Server**: lihat bagian 4.
- **npm**: setelah `npm install`, jalankan `npm start`. Game terbuka di `http://localhost:8080`.
- **Python** (bila terpasang): jalankan `python -m http.server 8080` di folder project, lalu buka `http://localhost:8080`.

Browser yang disarankan: Chrome, Edge, atau Firefox versi terbaru dengan akselerasi hardware aktif (dibutuhkan WebGL).

## 6. Cara memainkan game

Di menu utama, pilih **Permainan baru**. Tutorial singkat 7 langkah akan muncul. **Kartu misi** di kiri atas selalu menunjukkan langkah berikutnya beserta hadiahnya.

Alur permainan:

**Rencanakan → Bangun → Tanam → Panen → Olah → Jual → Riset → Otomatiskan → Perluas**

1. Gerakkan **Farm Manager** (karakter bertopi hijau dengan cincin & penanda emas). Tanam Selada dan Wortel di dua lahan awal, siram, panen, lalu jual di **Pasar**.
2. Bangun lebih banyak **Lahan Tanam** dan **Jalan**. Terima **Kontrak** untuk hadiah lebih besar.
3. Di level 2, bangun **Rumah Pekerja**, lalu rekrut pekerja. Pekerja *Tani* menanam ulang (sesuai "Tanaman rencana" lahan) dan memanen otomatis.
4. Bangun **Kantor Riset** untuk membuka tanaman baru, pabrik, mesin, truk, konveyor, dan peningkatan lainnya.
5. Bangun **Menara Air + Sprinkler** di dekat lahan agar tanaman tumbuh 30% lebih cepat dan kualitasnya naik.
6. Bangun pabrik, misalnya Penggilingan (Gandum → Tepung) atau Toko Roti (Tepung → Roti). Pabrik membutuhkan:
   - jalan yang menghubungkannya ke gudang,
   - operator (pekerja bertugas *Operator*), atau riset *Produksi Otomatis*,
   - pengangkut hasil: pekerja *Angkut*, **Garasi Truk**, atau **Konveyor** yang tersambung ke gudang.
7. Pasang **Penanam/Pemanen Otomatis** di tengah kelompok lahan. Mesin perlu diperbaiki saat ketahanannya habis.
8. Beli **wilayah baru** di menu Wilayah. Setiap wilayah punya bonus tanaman sendiri.
9. Pantau tombol **Masalah** (kanan atas) dan **Laporan Efisiensi**. Keduanya menjelaskan apa yang macet dan bagaimana memperbaikinya.

**Tahap perusahaan:** Lahan Kecil → Pertanian Berkembang → dengan Pekerja → dengan Fasilitas → dengan Pabrik → Otomatis → Beberapa Wilayah → Perusahaan Pertanian Besar.

## 7. Kontrol kamera & karakter

| Aksi | Mouse / Keyboard | Layar sentuh |
|---|---|---|
| Gerakkan Farm Manager | W A S D (relatif terhadap arah kamera) | — |
| Berlari | Tahan `Shift` sambil W A S D | — |
| Manajer berjalan ke titik | Klik kanan di tanah, atau klik ganda | Ketuk ganda di tanah |
| Interaksi Manajer (panen/tanam/siram/perbaiki/angkut) | `F` atau tombol **Aksi** | Tombol **Aksi** |
| Kamera ikuti Manajer / bebas | `C` atau tombol **Ikuti** | Tombol **Ikuti** |
| Pilih & ikuti Manajer | Klik karakternya atau tombol **Manajer** | Ketuk tombol **Manajer** |
| Geser kamera | Seret klik kiri (mode Pilih), seret klik kanan, atau tombol panah | Geser satu jari (mode Pilih) atau dua jari |
| Zoom | Roda mouse, atau `+` / `-` | Cubit dua jari |
| Putar kamera 90° | `Q` / `E` | — |
| Pilih objek / pekerja | Klik | Ketuk |
| Batal / kembali ke mode Pilih | `Esc` (atau klik kanan saat memakai alat) | Ketuk alat **Pilih** |
| Putar bangunan | `R` | Tombol **Putar** di panel objek |
| Hapus objek terpilih | `Delete` | Tombol **Hapus** |
| Jeda / lanjut | `Spasi` | Tombol **II** |
| Kecepatan 1×/2×/3× | `1` `2` `3` | Tombol kecepatan |
| Menu bangun / alat panen | `B` / `H` | Toolbar |

Menggeser kamera secara manual melepas mode ikuti; menggerakkan Manajer dengan WASD menyalakannya kembali.

## 8. Cara menanam dan memanen

**Menanam**
- Klik alat **Tanam**, pilih tanaman, lalu klik atau seret di atas lahan kosong. Banyak lahan bisa ditanami sekaligus dengan diseret.
- Cara lain: pilih sebuah lahan lalu klik tombol tanaman di panel objek.
- Dengan **Farm Manager**: berdiri di/dekat lahan kosong lalu tekan `F`. Manajer menanam tanaman rencana lahan (atau tanaman terakhir yang kamu pilih).
- **Menyiram**: dekati lahan yang sedang tumbuh lalu tekan `F`. Siraman mempercepat pertumbuhan 25% selama 4 menit dan menghitung sebagai air untuk kualitas. Pekerja Tani juga menyiram lahan yang tidak terjangkau sprinkler.
- Bibit diambil dari lumbung. Jika stok habis dan kebijakan *Beli bibit otomatis* aktif (menu Gudang), bibit dibeli saat menanam. Bibit grosir (20+, diskon 15%) tersedia di Pasar → Beli bibit.

**Waktu tumbuh (waktu game, kecepatan 1×)**

| Tanaman | Waktu tumbuh |
|---|---|
| Selada | 5 menit |
| Wortel | 10 menit |
| Jagung | 20 menit |
| Tomat | 25 menit |
| Padi | 30 menit (butuh irigasi) |
| Gandum | 35 menit |
| Stroberi | 40 menit (butuh pupuk) |

**Memanen**
- Lahan yang siap panen menampilkan tanda ✓ hijau.
- Pakai alat **Panen** (`H`) lalu klik atau seret di atas lahan.
- Cara lain: pilih lahan lalu klik **Panen sekarang**, atau klik lahan yang sudah terpilih sekali lagi.
- Panen langsung oleh **Farm Manager** (`F` di dekat lahan) memberi **+10% hasil**.
- Hasil masuk gudang. Jika gudang penuh, panen ditolak dan tanaman tetap aman di lahan.

**Kualitas (★)** naik bila lahan dipupuk dan disiram sprinkler minimal separuh masa tumbuh. Kualitas lebih tinggi berarti hasil panen lebih banyak.

## 9. Cara membangun

1. Klik **Bangun** (`B`), pilih kategori (Pertanian, Infrastruktur, Gudang, Irigasi, Mesin, Pabrik, Dekorasi), lalu klik **Pilih & taruh**.
2. Arahkan kursor ke dunia. Pratinjau **hijau** berarti posisi valid; **merah** berarti tidak valid (alasannya tampil di bilah petunjuk bawah).
3. Klik untuk menaruh. Jalan, konveyor, pagar, dan lahan bisa dibangun beruntun dengan menyeret. Tahan `Shift` agar tetap di mode bangun untuk bangunan besar.
4. Tekan `R` untuk memutar sebelum menaruh.
5. Pilih objek yang sudah ada untuk **Pindahkan** (gratis), **Putar**, atau **Hapus** (uang kembali 50%).

Tata letak sangat berpengaruh:
- Pekerja berjalan 2× lebih cepat di jalan.
- Pabrik yang tidak terhubung jalan ke gudang tidak bisa berproduksi.
- Pabrik yang jauh dari gudang lebih lama mengambil bahan.
- Sprinkler harus berada dalam radius 7 dari Menara Air.
- Dekorasi di sekitar Rumah Pekerja menambah efisiensi pekerja (maksimal +10%).

## 10. Cara menyimpan progres

- **Otomatis**: tersimpan setiap 30 detik (bisa diubah di Pengaturan), saat tab disembunyikan, dan saat browser ditutup.
- **Manual**: tekan `Esc` atau ☰ → **Simpan sekarang**.
- Data disimpan di **LocalStorage** browser, lengkap dengan checksum dan satu salinan backup otomatis. Jika save utama rusak, game memulihkan dari backup.
- **Ekspor/Impor**: Pengaturan → *Ekspor save (.json)* untuk mencadangkan atau memindahkan progres ke browser lain; tempel isinya lalu klik *Impor save*.

> Save terikat pada browser dan alamat yang sama. Membuka game lewat `127.0.0.1:5500` (Live Server) dan `localhost:8080` (npm) menghasilkan save yang **berbeda**. Gunakan Ekspor/Impor untuk memindahkannya.

## 11. Cara melanjutkan permainan

Buka game, lalu pilih **Lanjutkan** di menu utama. Save dari versi sebelumnya (tanpa karakter) dimigrasikan otomatis: Farm Manager ditambahkan, pekerja lama mendapat penampilan & level, dan progres misi disesuaikan. Waktu sejak penyimpanan terakhir dihitung dari timestamp save, dan sebuah ringkasan "Selamat datang kembali" menampilkan apa yang terjadi selama kamu offline.

Yang **berjalan** saat offline:
- tanaman tumbuh;
- mesin otomatis menanam dan memanen;
- pabrik dengan *Produksi Otomatis* berproduksi;
- konveyor dan truk mengantar barang;
- riset berjalan.

Yang **berhenti** saat offline:
- pekerja beristirahat dan tidak digaji;
- kontrak dan pasar tidak berjalan, sehingga tenggat kontrak tidak hangus selama offline.

## Karakter manusia

**Farm Manager (karakter pemain)**
- Model 3D low poly original: jaket hijau tua, dasi & emblem emas, topi manajer, papan klip. Ada cincin emas di kaki dan penanda di atas kepala agar mudah ditemukan.
- Animasi: diam (bernapas & menoleh), berjalan, berlari, membawa barang, menanam, menyiram, memanen, memperbaiki mesin, memuat barang.
- Kemampuan: panen (+10%), tanam, siram (+25% tumbuh), perbaiki mesin (biaya 50%), angkut hasil pabrik/mesin (maks. 20) yang otomatis disetor saat berdiri di samping gudang.
- Mengawasi: pekerja dalam radius 4 tile bekerja **15% lebih cepat** (lingkaran biru muncul saat Manajer dipilih).
- Manajer bergerak dengan waktu nyata, sehingga tetap nyaman dikendalikan pada kecepatan 2×/3×. Saat game dijeda, Manajer ikut berhenti.

**Pekerja**
- Setiap pekerja punya penampilan unik: 5 bentuk tubuh (ramping, sedang, kekar, pendek, tinggi), 6 warna kulit, warna & gaya rambut, warna celana, serta variasi warna seragam.
- Seragam menandai peran: Tani = overall hijau + topi jerami, Angkut = rompi oranye + topi, Operator = celemek biru, Montir = baju ungu + helm kuning.
- Animasi kerja: menanam (berjongkok menggali), menyiram (gembor), memanen (membungkuk memetik), membawa peti, memuat barang, bekerja di panel pabrik, memperbaiki mesin dengan kunci pas, serta berjalan/berlari (lebih cepat di jalan).
- Tugas: **Tani** (tanam, panen, siram, bawa ke gudang), **Angkut**, **Operator** pabrik, **Montir** (memperbaiki mesin otomatis di bawah 60%), **Istirahat**.
- Manajemen: rekrut, lihat status & riwayat kerja, atur tugas, prioritas, dan area kerja per wilayah.
- Progres: XP dari setiap pekerjaan, level 1–5 (Magang → Master), +6% efisiensi per level. Tombol **Latih** menaikkan level dengan biaya.

---

## Fitur lengkap

| Sistem | Isi |
|---|---|
| Dunia 3D | Kamera ortografis isometrik, bayangan dinamis, 9 wilayah dengan hutan, bebatuan, sungai, dan bukit |
| Farm Blueprint | Grid 36×36, preview, validasi, pilih/pindah/putar/hapus, bangun dengan menyeret, jaringan jalan, dan pathfinding A* |
| Tanaman | 7 tanaman, masing-masing dengan model 3D dan 4 tahap tumbuh sendiri; kualitas 1–3★, pupuk, irigasi, dan bonus wilayah |
| Ekonomi | Saldo, harga bibit/jual/produk, biaya bangunan, gaji, biaya produksi, perawatan, dan buku kas; transaksi divalidasi (tanpa saldo atau stok negatif) |
| Gudang | Kapasitas gabungan Gudang/Silo, peringatan penuh, lumbung bibit & pupuk terpisah |
| Karakter | Farm Manager yang dapat dikendalikan, pekerja dengan tubuh & seragam bervariasi, rig bersendi dengan 10 animasi prosedural |
| Pekerja | Rekrut, tugas (Tani/Angkut/Operator/Montir/Istirahat), prioritas, area kerja, XP & level, pelatihan, pengawasan Manajer, gaji |
| Pabrik | 10 fasilitas: Pengompos, Penggilingan, Toko Roti, Dapur Saus, Kandang Sapi, Pabrik Keju, Selai, Keripik, Penggilingan Padi, Pengemas Salad |
| Otomatisasi | Penanam & Pemanen Otomatis (dengan keausan), Menara Air + Sprinkler, Garasi Truk (2 truk), Konveyor, Produksi Otomatis, dan deteksi masalah beserta solusi |
| Riset | 30 teknologi bertingkat: tanaman, pabrik, mesin, kapasitas, efisiensi, harga pasar, izin wilayah |
| Pasar & kontrak | Harga dinamis mengikuti permintaan dan tren, kontrak dengan tenggat, reputasi, serta kontrak tantangan (level 6+) |
| Ekspansi | 9 wilayah dengan harga, syarat level, dan bonus berbeda; wilayah sudut membutuhkan riset izin |
| Efisiensi | Skor 7 aspek (produktivitas, pengangkutan, gudang, mesin, pekerja, biaya, kelancaran produksi) beserta saran |
| Progres | Level & XP, 21 misi berantai, 8 tahap perusahaan, statistik |
| Audio | Musik ambient dan efek suara yang dibangkitkan dengan Web Audio; volume musik dan efek terpisah |
| UI | Menu utama, Lanjutkan, Pengaturan, HUD, 11 panel, inspektor objek, menu jeda, tutorial; responsif desktop, ponsel landscape, dan potret |

## Struktur project

```
FIELDVERSE/
├── index.html                 Struktur halaman & import map Three.js
├── package.json / package-lock.json
├── README.md
├── docs/                      Dokumentasi pengujian, aset, & keterbatasan
├── public/assets/icons/       Favicon (SVG original)
├── scripts/copy-vendor.mjs    Menyalin Three.js ke src/vendor
├── tests/run-tests.mjs        24 pengujian logika (npm test)
└── src/
    ├── main.js                Aplikasi: loop, menu, save/load, event → efek
    ├── core/                  Konstanta, utilitas, EventBus
    ├── data/                  Tanaman, barang, bangunan, riset, wilayah, misi, karakter
    ├── game/                  Game (orkestrasi & API aksi), state awal
    ├── systems/               Grid, Ekonomi, Gudang, Tanaman, Pasar, Pekerja, Manajer,
    │                          Produksi, Logistik, Otomatisasi, Riset, Kontrak,
    │                          Ekspansi, Progres, Masalah, Efisiensi
    ├── save/                  SaveSystem (checksum, backup, offline)
    ├── render/                Scene, kamera, model prosedural, dunia, efek,
    │                          CharacterRig (karakter manusia & animasi)
    ├── input/                 Mouse, keyboard, layar sentuh
    ├── ui/                    UIManager, panel, inspektor, layar menu
    ├── audio/                 AudioManager (Web Audio)
    ├── styles/main.css
    └── vendor/                three.module.min.js (+ lisensi MIT)
```

Logika game (`src/game`, `src/systems`) tidak bergantung pada Three.js, sehingga bisa diuji di Node.js tanpa browser.

## Pengujian

```bash
npm test
```

Perintah ini menjalankan 24 pengujian logika (alur inti, ekonomi, gudang, pekerja, riset, pabrik, truk, konveyor, irigasi, kontrak, ekspansi, save/load, data rusak, offline growth, misi, efisiensi, Farm Manager, aktivitas & level pekerja, migrasi save lama). Detail pengujian browser yang sudah dilakukan ada di `docs/TESTING.md`.

## Pemecahan masalah

| Gejala | Solusi |
|---|---|
| Layar berhenti di "Menyiapkan ladang…" | Game dibuka via `file://`. Jalankan lewat Live Server atau `npm start`. |
| Pesan "WebGL tidak tersedia" | Aktifkan akselerasi hardware di pengaturan browser, atau perbarui driver grafis. |
| FPS rendah | Pengaturan → Bayangan *Rendah/Mati* dan Kualitas render *Rendah*. Aktifkan *Tampilkan FPS* untuk memantau. |
| Tidak ada suara | Browser baru mengizinkan audio setelah ada klik pertama. Periksa juga volume di Pengaturan. |
| Manajer bergerak lambat | FPS rendah: turunkan kualitas render & bayangan di Pengaturan. |
| Tombol Lanjutkan tidak aktif | Belum ada save di browser/alamat ini (lihat catatan di bagian 10). |

## Lisensi & originalitas

Semua model 3D, ikon, tekstur, musik, dan efek suara dibuat secara prosedural/original untuk project ini. Tidak ada aset dari game lain. Three.js berlisensi MIT (`src/vendor/THREE_LICENSE.txt`). Lihat `docs/ASSETS.md`.
