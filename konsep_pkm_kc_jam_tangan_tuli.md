# Konsep Lengkap PKM-KC 2027: Jam Tangan Asistif Luring (*Offline Edge Audio AI*) untuk Penyandang Tunarungu

---

## 1. Kandidat Judul

1. **Opsi 1 (19 kata):**
   *Purwarupa Jam Tangan Asistif Luring Berbasis Kecerdasan Buatan untuk Deteksi Suara Bahaya dan Panggilan Nama bagi Penyandang Tunarungu*
2. **Opsi 2 (19 kata):**
   *Rancang Bangun Jam Tangan Cerdas Luring Pendeteksi Suara Bahaya dan Panggilan Nama Berbasis Pembelajaran Mesin untuk Penyandang Tunarungu*

---

## 2. Masalah, *State of the Art*, dan Kebaruan (*Gap* Rumus Juri)

### Masalah Nyata
Penyandang tunarungu (Teman Tuli) menghadapi dua risiko kritis setiap hari:
1. **Keselamatan Lingkungan:** Tidak mendengar suara bahaya mendadak (klakson kendaraan, sirene ambulans/pemadam, bel palang kereta api, alarm kebakaran/bencana) saat berada di jalan raya, rumah, maupun ruang publik.
2. **Hambatan Interaksi Sosial:** Tidak menyadari ketika dipanggil namanya dari belakang atau samping oleh keluarga, dosen, teman, atau petugas di tempat umum, sehingga sering terjadi salah paham.

### Posisi Kebaruan vs Solusi yang Sudah Ada (*Juri-Proof*)
Agar tidak dicap *"sudah pernah dibuat"*, kita secara jujur mengutip produk/riset terdahulu di Bab 2 lalu menonjolkan **celah (*gap*)** yang kita selesaikan:

| Pembanding | Keunggulan | Kelemahan (*Gap* yang Kita Jawab) |
| :--- | :--- | :--- |
| **SoundWatch** *(Univ. of Washington)* | Deteksi suara lingkungan di *smartwatch* | Butuh *smartwatch* komersial mahal + umumnya bergantung pada HP pendamping; tidak ada deteksi panggilan nama personal & balasan suara 2-arah. |
| **Neosensory Buzz** *(Komersial AS)* | Pola getar spektrum suara di pergelangan | Harga sangat mahal (jutaan rupiah); hanya mengubah frekuensi jadi getaran umum, tidak memberi label bahaya lokal Indonesia atau panggilan nama. |
| **Avion** *(ITB) & Gelang ESP32 Biasa* | Ubah suara klakson/keras jadi getaran | Umumnya berbasis *threshold* sederhana atau 1 jenis bahaya saja; belum memisahkan panggilan nama personal (*Few-Shot*) dan belum punya balasan suara cepat 2-arah. |
| **Purwarupa Kita (PKM-KC 2027)** | **100% Luring (*Offline Edge AI*), Personal & 2-Arah** | **(1) Dual-Branch Edge AI** di ESP32-S3 tanpa HP/internet (< 250 ms), **(2) *Few-Shot* Panggilan Nama Personal** (cukup rekam 3–5x tanpa *retraining* berat), **(3) Pola Haptik Presisi + Balasan Suara Cepat 1-Sentuhan (*Quick Voice Reply*)**. |

---

## 3. Arsitektur Sistem & Metode Teknis (*100% Home Turf D4 IT*)

### A. Alur Kerja Sistem (*End-to-End*)
```
[Suara Lingkungan / Panggilan Nama]
                │
                ▼
  [Mikrofon Digital I2S (INMP441)]  ◄── (Digital langsung, anti-ribet analog!)
                │
                ▼
  [ESP32-S3: Pre-Processing + Voice Activity Detection (VAD) + Filter Noise]
                │
        ┌───────┴───────────────────────────────────────┐
        ▼                                               ▼
[Cabang 1: Edge AI Suara Bahaya]              [Cabang 2: Few-Shot Panggilan Nama]
 • TinyML 1D-CNN / DS-CNN (MFCC)               • Ekstraksi MFCC / Audio Embedding
 • Klasifikasi: Klakson | Sirene | Alarm |     • Pencocokan Cosine Similarity / DTW
   Palang Kereta | Noise Jalanan Indonesia       vs 3–5 sampel nama tersimpan
        │                                               │
        ▼                                               ▼
[ALERT BAHAYA]                                [ALERT DIPANGGIL]
 • Getar Cepat & Kuat (DRV2605L LRA)           • Getar Ritmis Halus (2x ketukan)
 • Layar Merah + Ikon Bahaya Besar             • Layar Biru/Hijau: "Ada yang Memanggil!"
                                                        │
                                                        ▼ (Pengguna tap 1 tombol)
                                              [RESPONS BALIK 2-ARAH (Speaker Mini)]
                                               • Suara TTS otomatis: "Sebentar, saya menoleh" /
                                                 "Halo, saya Teman Tuli, mohon bicara perlahan"
```

### B. Keunggulan Teknis Desain Ini
1. **Mikrofon Digital I2S (`INMP441`):** Langsung mengirim data audio digital bersih ke ESP32-S3 — **tidak perlu merancang rangkaian pre-amp analog op-amp dari nol** yang rawan gagal bagi tim Informatika!
2. **Driver Haptik Khusus (`DRV2605L` + Motor LRA) & *Smart Haptic Alarm*:** Bukan sekadar motor getar on/off biasa, tapi punya pustaka efek getaran presisi sehingga pola getar *"Klakson"*, *"Sirene"*, *"Alarm"*, dan *"Dipanggil Nama"* terasa berbeda di kulit pergelangan — sekaligus berfungsi sebagai **alarm bangun tidur bergetar bertingkat** (sangat membantu Teman Tuli bangun tidur tanpa mengandalkan suara alarm HP).
3. ***Few-Shot Keyword Spotting* untuk Nama Panggilan:**
   - Pengguna/keluarga cukup membuka halaman pengaturan lokal di HP (terhubung ke WiFi-AP/BLE jam tangan) lalu **merekam nama panggilan 3–5 kali** (disarankan dari suara laki-laki & perempuan agar tahan perbedaan nada suara).
   - Jam langsung menyimpan vektor fiturnya di memori internal (*flash*) dan mengenalinya secara ***offline*** tanpa perlu melatih ulang jaringan saraf!
4. **Privasi 100% Terjaga:** Karena seluruh pemrosesan audio terjadi secara lokal (*on-device*) di ESP32-S3, tidak ada rekaman percakapan yang dikirim ke server/cloud.
5. **Fitur Pendukung Harian (*Zero* Tambahan Hardware):** Selain alarm bangun tidur bergetar bertingkat, jam tangan juga mendukung pengenalan suara rumah tangga (ketukan pintu/bel rumah, tangisan bayi) serta indikator tingkat kebisingan ruangan secara visual.

---

## 4. Rencana Pengujian & Bukti Ilmiah (4 Bulan Pelaksanaan)

### A. Pengujian Teknis Terukur (Bukti PKP2 & PIMNAS)
1. **Uji Akurasi Klasifikasi Suara Bahaya (*Edge AI*):**
   - Menggunakan dataset gabungan (*ESC-50 / UrbanSound8K* + rekaman lapangan langsung di Surabaya: klakson motor/truk, sirene ambulans, bel palang kereta api, alarm).
   - Metrik: *Accuracy, Precision, Recall, F1-Score*, dan *Confusion Matrix* pada 3 level kebisingan: **Ruang Tenang (~40 dB)**, **Semi-Ramai (~60 dB)**, dan **Jalan Raya (~75–80 dB)**.
2. **Uji *Few-Shot* Panggilan Nama Lintas Pembicara:**
   - Mengukur tingkat keberhasilan deteksi (*True Positive Rate*) dan *False Alarm Rate* ketika nama dipanggil oleh orang berbeda (suara pria & wanita) pada jarak **1 m, 2 m, dan 3 m**.
3. **Uji Performa Perangkat (*Embedded Benchmark*):**
   - Mengukur **latensi respons** (target < 250 ms dari suara masuk hingga jam bergetar), penggunaan RAM/Flash di ESP32-S3, dan **daya tahan baterai** dalam pemakaian aktif.
4. **Uji Kegunaan (*Usability Testing — SUS*) bersama Pengguna Nyata:**
   - Melakukan uji coba langsung & kuesioner kenyamanan pola getar/layar bersama **komunitas Teman Tuli / SLB-B di Surabaya** *(sebagai responden validasi/uji pengguna, bukan mitra formal agar tetap murni PKM-KC)*.

### B. Skenario *Live Demo* 3 Menit di Depan Juri PIMNAS
1. Pakaikan jam tangan langsung ke pergelangan tangan juri.
2. Daftarkan nama panggilan juri secara langsung (3x ucap dalam ~15 detik lewat fitur *Few-Shot*).
3. Salah satu anggota tim memanggil nama juri dari belakang → **jam di tangan juri langsung bergetar ritmis & layar menampilkan `"Ada yang Memanggil!"`**.
4. Juri menekan 1 tombol di layar jam → **jam mengeluarkan balasan suara sopan** (*"Sebentar, saya menoleh"*).
5. Putar suara klakson/sirene → **pola getar langsung berubah menjadi getar darurat kuat + ikon bahaya berkedip merah** (100% *offline* tanpa WiFi/HP!).

---

## 5. Pembagian 5 Peran Tim (Sesuai Skill D4 IT PENS)

| Anggota | Peran Utama | Tanggung Jawab Inti |
| :--- | :--- | :--- |
| **Jojo** | **Ketua Tim & Lead *Edge AI*** | Koordinator, riset & training model AI (*TinyML* klasifikasi suara bahaya + algoritma *Few-Shot* panggilan nama), integrasi *pipeline* audio I2S + *Edge AI* di ESP32-S3, serta penghubung dosen pendamping & AKSARA PENS. |
| **Narayana** *(Rayen)* | **Lead *Firmware*, Sistem & Aplikasi Pendamping** | Pengembangan *firmware* ESP32-S3, aplikasi/web lokal pendamping (registrasi sampel nama panggilan & pengaturan pesan balasan), serta pengujian performa sistem. |
| **Naura** | **Lead Hardware & *Wearable Integration*** | Integrasi ESP32-S3 + layar sentuh bulat + Mic I2S + Driver Haptik DRV2605L + Speaker MAX98357A + baterai LiPo + desain PCB kompak. |
| **Novia** *(Vivi)* | **Lead UI/UX, Desain 3D Casing & Medsos** | Desain antarmuka layar jam (kontras tinggi & ramah Teman Tuli), desain 3D *casing* jam tangan, diagram proposal, video demo, & konten/iklan medsos wajib. |
| **Azza** | **Lead Administrasi, Riset, Validasi & RAB** | Audit mutlak **27 Item Checklist Tahap 1**, pengelola RAB & Logbook, koordinasi uji *usability* ke komunitas Teman Tuli/SLB-B Surabaya, & Daftar Pustaka Harvard Style. |

---

## 6. Simulasi RAB (Patuh Tabel 4.1 Resmi, Batas 60/15/30/15 & Maks Rp1 Juta/Item)

- ✅ **Total Usulan:** **Rp9.000.000** (Belmawa **Rp7.000.000** + Perguruan Tinggi **Rp2.000.000** + Instansi Lain **Rp0**).
- ✅ **Bahan Habis Pakai = 51,1%** *(punya buffer aman hampir 9% di bawah batas maks 60%!)*.
- ✅ **Semua item ≤ Rp1.000.000** & bebas dari 8 pengeluaran terlarang (slide hal. 33).

### A. Rekapitulasi Format Tabel 4.1 Panduan PKM

| No | Jenis Pengeluaran | Sumber Dana | Besaran Dana (Rp) | Cek Persen |
| :-: | :--- | :--- | :---: | :---: |
| **1** | **Bahan habis pakai** *(komponen wearable, sensor audio/haptik, alat bantu uji suara, filamen casing, ATK)* — **maksimum 60%** | Belmawa | 4.300.000 | |
| | | Perguruan Tinggi | 300.000 | |
| | | Instansi Lain *(jika ada)* | 0 | **51,1%** *(≤ 60% ✅)* |
| **2** | **Sewa dan jasa** *(jasa cetak PCB kompak pihak ketiga, jasa 3D print SLA resin casing, fasilitas lab PT)* — **maksimum 15%** | Belmawa | 850.000 | |
| | | Perguruan Tinggi | 500.000 | |
| | | Instansi Lain *(jika ada)* | 0 | **15,0%** *(≤ 15% ✅)* |
| **3** | **Transportasi lokal** *(rekam dataset jalanan Surabaya, validasi SLB-B/komunitas Tuli, belanja komponen)* — **maksimum 30%** | Belmawa | 1.050.000 | |
| | | Perguruan Tinggi | 700.000 | |
| | | Instansi Lain *(jika ada)* | 0 | **19,4%** *(≤ 30% ✅)* |
| **4** | **Lain-lain** *(kuota internet ≤ Rp100rb/bln, komputasi/cloud ≤ 6 bln, iklan/adsense medsos wajib)* — **maksimum 15%** | Belmawa | 800.000 | |
| | | Perguruan Tinggi | 500.000 | |
| | | Instansi Lain *(jika ada)* | 0 | **14,4%** *(≤ 15% ✅)* |
| | **Jumlah** | | **9.000.000** | **100%** |
| | **Rekap Sumber Dana** | Belmawa | **7.000.000** | *(Interval 5–8 jt ✅)* |
| | | Perguruan Tinggi | **2.000.000** | *(Maks 2 jt ✅)* |
| | | Instansi Lain | **0** | *(Maks 1 jt ✅)* |
| | | **Jumlah** | **9.000.000** | *(Maks 11 jt ✅)* |

> *Catatan proposal:* Hapus kolom "Cek Persen" saat dipindahkan ke dokumen Word proposal agar persis 4 kolom sesuai Tabel 4.1 resmi!

### B. Rincian Belmawa (Rp7.000.000 — Semua Item ≤ Rp1.000.000)

1. **Bahan Habis Pakai — Belmawa (Rp4.300.000):**
   - ESP32-S3 Round Touch Display DevKit (2 unit: 1 prototipe utama + 1 unit uji/cadangan) @Rp400.000 = **Rp800.000**
   - Modul Mikrofon Digital I2S `INMP441` (4 pcs) = **Rp200.000**
   - Modul Driver Haptik `DRV2605L` + Motor Getar LRA (4 set) = **Rp400.000**
   - Modul Audio Amplifier I2S `MAX98357A` + Speaker Mini 8Ω (4 set) = **Rp250.000**
   - Baterai LiPo 3,7V 600–800 mAh + Modul BMS/Charger USB-C (4 set) = **Rp300.000**
   - Strap jam tangan silikon + konektor fleksibel + kabel silikon + timah/flux = **Rp350.000**
   - Komponen pendukung SMD, pin header, tombol taktil & suku cadang prototipe = **Rp600.000**
   - *Sound Level Meter* digital mini (alat kalibrasi desibel pengujian 40/60/80 dB) = **Rp300.000**
   - Speaker portabel referensi (untuk pemutaran standar pengujian suara bahaya) = **Rp400.000**
   - Filamen 3D print (PLA/TPU) + bahan finishing casing uji awal = **Rp400.000**
   - ATK & kebutuhan dokumentasi pengujian = **Rp300.000**
2. **Sewa dan Jasa — Belmawa (Rp850.000):**
   - Jasa fabrikasi cetak PCB *custom* kompak pihak ketiga = **Rp450.000**
   - Jasa 3D Print presisi SLA Resin *casing* jam tangan ergonomis pihak ketiga = **Rp400.000**
3. **Transportasi Lokal — Belmawa (Rp1.050.000):**
   - Transportasi perekaman dataset suara jalanan/stasiun di Surabaya, kunjungan validasi ke SLB-B / Komunitas Teman Tuli Surabaya, dan belanja komponen = **Rp1.050.000**
4. **Lain-lain — Belmawa (Rp800.000):**
   - Kuota internet tim (4 bulan × Rp100.000/bulan) = **Rp400.000**
   - Sewa layanan komputasi *cloud* / GPU training AI (maks 6 bulan) = **Rp200.000**
   - Biaya *adsense* / iklan media sosial wajib (Instagram/TikTok) = **Rp200.000**
