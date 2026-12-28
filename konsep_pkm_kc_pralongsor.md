# Konsep Lengkap PKM-KC 2027: Sistem Deteksi Dini Pra-Longsor Berbasis Sinyal Akustik-Mikroseismik, *Hybrid Edge AI*, dan LoRa *Off-Grid*

---

## 1. Kandidat Judul

1. **Opsi 1 (19 kata):**
   *Purwarupa Sistem Deteksi Dini Pra-Longsor Berbasis Kecerdasan Buatan Tepi dan Sinyal Akustik Mikroseismik dengan Estimasi Waktu Kritis*
2. **Opsi 2 (18 kata):**
   *Rancang Bangun Sistem Peringatan Dini Pra-Longsor Mandiri Daya Berbasis Sinyal Akustik Mikroseismik dan Pembelajaran Mesin Tepi*

---

## 2. Masalah, *State of the Art*, dan Kebaruan (*Gap* Rumus Juri)

### Masalah Nyata
Alat pemantau longsor konvensional (seperti *ekstensometer* atau *tiltmeter*) baru memberikan peringatan ketika massa tanah **sudah mulai bergeser** di permukaan. Pada fase tersebut, waktu evakuasi warga sekitar lereng dan pengguna jalan sangat sempit sehingga risiko korban jiwa tetap tinggi.

### Posisi Kebaruan vs Solusi yang Sudah Ada (*Juri-Proof*)
Agar kuat di mata reviewer, kita secara jujur mengutip solusi konvensional dan riset terdahulu di Bab 2 lalu menonjolkan **celah (*gap*)** yang kita selesaikan:

| Pembanding | Keunggulan | Kelemahan (*Gap* yang Kita Jawab) |
| :--- | :--- | :--- |
| **EWS Longsor Konvensional** *(Ekstensometer / Tiltmeter)* | Stabil mendeteksi pergeseran makro lereng | Baru memberi peringatan **saat tanah sudah bergerak** sehingga *lead time* evakuasi sangat sempit. |
| **Slope ALARMS** *(Loughborough Univ., UK)* | Pionir deteksi *Acoustic Emission* via *Active Waveguide* | Biaya sangat mahal untuk skala desa di Indonesia, umumnya berbasis *ring-down count threshold*, dan belum menyediakan dashboard estimasi waktu kritis untuk warga awam. |
| **Purwarupa Kita (PKM-KC 2027)** | ***Hybrid Physics-Informed Edge AI*, *Off-Grid* & Mudah Diakses** | **(1) *Edge AI (TinyML)*** penyaring *noise* hujan/kendaraan/angin pada rentang akustik-mikroseismik (100 Hz – 20 kHz), **(2) Arsitektur LoRa *Off-Grid* + Panel Surya** biaya rendah tanpa internet/PLN, **(3) Kalkulasi *Inverse Velocity* (Fukuzono) + Dashboard Web/PWA** berisi rentang estimasi waktu kritis & *confidence score*. |

---

## 3. Arsitektur Sistem & Metode Teknis

### A. Alur Kerja Sistem (*End-to-End*)
```
[Tanah Lereng (Retakan Mikro + Kejenuhan Air)]
                │
                ▼
  [Active Waveguide (Pipa Baja + Kerikil)]
                │
                ▼
  [Piezoelektrik / Contact Mic + Geophone (100 Hz–20 kHz) via ADC I2S 24-bit]
  + [Capacitive Soil Moisture] + [IMU MPU6050 (Pembanding Pergeseran)]
                │
                ▼
  [ESP32-S3: Edge AI Unit (TinyML 1D-CNN)]
   • Ekstraksi Fitur (FFT / MFCC / RMS / Hit Rate)
   • Klasifikasi: Normal | Noise (Hujan/Kendaraan/Angin) | Pra-Longsor
   • Fusi Multi-Sensor → Status: Hijau / Kuning / Merah
                │
        ┌───────┴──────────────────────────────────┐
        ▼                                          ▼ (LoRa 433/915 MHz — tanpa internet)
[Sirene 12V & Lampu Strobo]              [Gateway Pos Pantau / BPBD]
 (otomatis aktif saat Merah)                       │
                                                   ▼
                                         [Server: Hybrid Physics-Informed AI]
                                          • Hitung Fukuzono Inverse Velocity (1/v)
                                            dari laju retakan bersih (AE Hit Rate)
                                          • Faktor koreksi kelembapan tanah
                                                   │
                                                   ▼
                                         [Dashboard Web/PWA + QR Code + Alert WA/Telegram]
                                          • Status Warna + Rentang Estimasi Waktu & Confidence
                                          • Grafik Tren 1/v & Kelembapan Real-Time
```

### B. Keunggulan Teknis Desain Ini
1. **Rentang Akustik-Mikroseismik (100 Hz – 20 kHz) dengan ADC Audio I2S 24-bit (`PCM1808`):**
   - Tidak memaksakan *sampling* ultrasonik 100 kHz di ADC internal ESP32 dan tidak merakit rangkaian op-amp analog diskrit dari nol — memakai modul *pre-amp*/ADC I2S *off-the-shelf* yang jauh lebih stabil untuk tim Informatika.
2. **Pendekatan *Hybrid Physics-Informed AI* (Anti-*Overclaim*):**
   - **Peran AI (*Edge AI* — 1D-CNN):** Fokus pada hal yang 100% bisa dilatih dan diuji akurat di *testbed*, yaitu menyaring *noise* hujan/kendaraan dan mengekstrak laju sinyal murni `Pra-Longsor`.
   - **Peran Fisika Geoteknik (*Fukuzono Inverse Velocity*):** Menghitung proyeksi waktu kritis dari laju retakan bersih ($\frac{1}{v(t)} = A(t_f - t)$) tanpa membutuhkan ratusan data longsor gunung asli.
3. **Tampilan Rentang + *Confidence Score* di Dashboard Web/PWA:**
   - **Hijau (Aman):** `"Stabil — Tidak Ada Indikasi Keruntuhan"` *(tidak menampilkan angka waktu saat aman)*.
   - **Kuning (Waspada) / Merah (Siaga):** Menampilkan **rentang estimasi waktu menuju kritis + skor keyakinan** beserta grafik tren $1/v$, akses 1-scan via **QR Code**, dan notifikasi otomatis WhatsApp/Telegram.
   - *Batasan ilmiah jujur:* Validasi akurasi *countdown* dilakukan pada **skala uji dipercepat (menit–jam)** di *testbed*, sedangkan skala jam/hari merupakan mekanisme proyeksi untuk skenario lereng lapangan.

---

## 4. Rencana Pengujian & Bukti Ilmiah (4 Bulan Pelaksanaan)

### A. Pengujian Teknis Terukur (Bukti PKP2 & PIMNAS)
1. **Pembuatan *Landslide Sandbox Testbed* Kompak (~1,2 m × 0,6 m × 0,6 m):**
   - Satu sisi menggunakan **akrilik transparan** agar retakan tanah terlihat dan terdokumentasi video, dilengkapi *sprinkler* hujan buatan.
2. **Uji Keunggulan Waktu (*Lead Time*) & Validasi *Inverse Velocity*:**
   - Membandingkan selisih waktu deteksi sistem akustik-mikroseismik kita vs sensor kemiringan konvensional (`MPU6050`) saat simulasi hujan hingga longsor, serta menghitung error (*MAE/MAPE*) antara estimasi waktu kritis dan waktu longsor aktual di *testbed*.
3. **Uji Akurasi *Edge AI* Anti-*Noise*:**
   - Mengukur *Accuracy, Precision, Recall, F1-Score*, dan *Confusion Matrix* saat diberi gangguan hujan buatan, ketukan/simulasi kendaraan, dan getaran lingkungan.
4. **Uji Komunikasi LoRa & Daya *Off-Grid*:**
   - Mengukur jarak jangkau LoRa (*RSSI/SNR*) di area terbuka dan ketahanan baterai + panel surya dalam operasi kontinu.
5. **Validasi Ahli (Narasumber Non-Mitra):**
   - Konsultasi metodologi dan interpretasi kurva *Inverse Velocity* dengan dosen Teknik Sipil/Geofisika (mis. ITS) atau BPBD sebagai validator ilmiah *(bukan mitra formal agar tetap murni PKM-KC)*.

### B. Skenario *Live Demo* 3 Menit di Depan Juri PIMNAS
1. Tunjukkan prototipe node *off-grid* + *gateway* + dashboard *real-time* yang bisa dibuka langsung dari HP juri via **QR Code**.
2. Beri gangguan buatan (siraman air/ketukan) pada modul sensor → dashboard tetap berstatus **Hijau** (*noise* tersaring oleh *Edge AI*).
3. Simulasikan lonjakan pola retakan mikro pra-longsor + kelembapan tinggi → dalam hitungan detik status berubah ke **Kuning/Merah**, **sirene & strobo menyala**, kurva $1/v$ dan rentang estimasi waktu kritis muncul di HP juri, serta notifikasi Telegram/WA langsung masuk — seluruh komunikasi node ke gateway berjalan via **LoRa tanpa internet**.

---

## 5. Pembagian 5 Peran Tim (Sesuai Skill D4 IT PENS)

| Anggota | Peran Utama | Tanggung Jawab Inti |
| :--- | :--- | :--- |
| **Jojo** | **Ketua Tim & Lead *Edge AI*** | Koordinator, riset & training model AI (*TinyML* klasifikasi sinyal pra-longsor vs *noise* + *pipeline* audio/getaran I2S di ESP32-S3), serta penghubung dosen pendamping & AKSARA PENS. |
| **Narayana** *(Rayen)* | **Lead *Firmware*, Sistem & Dashboard** | Pengembangan *firmware* ESP32-S3 + komunikasi LoRa, *backend* kalkulasi *Inverse Velocity*, dashboard Web/PWA, serta notifikasi WA/Telegram. |
| **Naura** | **Lead Hardware, Sensor & *Testbed*** | Integrasi sensor (*Piezo/Geophone*, ADC I2S, *Soil Moisture*, MPU6050), sistem panel surya + baterai *off-grid*, *Active Waveguide*, serta perakitan miniatur lereng uji (*testbed*). |
| **Novia** *(Vivi)* | **Lead UI/UX, Desain 3D & Medsos** | Desain tampilan dashboard ramah warga, ilustrasi 3D alat & *testbed*, diagram proposal, video pengujian, serta pengelolaan konten & iklan medsos wajib. |
| **Azza** | **Lead Administrasi, Riset, Validasi & RAB** | Audit mutlak **27 Item Checklist Tahap 1**, pengelola RAB & Logbook, riset jurnal geoteknik (Harvard Style urut A–Z), serta koordinasi validasi ahli/BPBD. |

---

## 6. Simulasi RAB (Patuh Tabel 4.1 Resmi, Batas 60/15/30/15 & Maks Rp1 Juta/Item)

- ✅ **Total Usulan:** **Rp9.500.000** (Belmawa **Rp7.500.000** + Perguruan Tinggi **Rp2.000.000** + Instansi Lain **Rp0**).
- ✅ **Bahan Habis Pakai = 53,2%** *(buffer aman hampir 7% di bawah batas maks 60%!)*.
- ✅ **Semua item ≤ Rp1.000.000** & bebas dari 8 pengeluaran terlarang.

### A. Rekapitulasi Format Tabel 4.1 Panduan PKM

| No | Jenis Pengeluaran | Sumber Dana | Besaran Dana (Rp) | Cek Persen |
| :-: | :--- | :--- | :---: | :---: |
| **1** | **Bahan habis pakai** *(komponen elektronik, sensor, sistem daya, material waveguide & testbed kompak)* — **maksimum 60%** | Belmawa | 4.750.000 | |
| | | Perguruan Tinggi | 300.000 | |
| | | Instansi Lain *(jika ada)* | 0 | **53,2%** *(≤ 60% ✅)* |
| **2** | **Sewa dan jasa** *(jasa cetak PCB node pihak ketiga, jasa las/potong akrilik testbed, fasilitas lab PT)* — **maksimum 15%** | Belmawa | 900.000 | |
| | | Perguruan Tinggi | 500.000 | |
| | | Instansi Lain *(jika ada)* | 0 | **14,7%** *(≤ 15% ✅)* |
| **3** | **Transportasi lokal** *(belanja komponen, ambil sampel tanah, konsultasi ahli/BPBD, uji jangkau LoRa)* — **maksimum 30%** | Belmawa | 1.050.000 | |
| | | Perguruan Tinggi | 700.000 | |
| | | Instansi Lain *(jika ada)* | 0 | **18,4%** *(≤ 30% ✅)* |
| **4** | **Lain-lain** *(kuota internet ≤ Rp100rb/bln, VPS/domain ≤ 6 bln, iklan/adsense medsos wajib)* — **maksimum 15%** | Belmawa | 800.000 | |
| | | Perguruan Tinggi | 500.000 | |
| | | Instansi Lain *(jika ada)* | 0 | **13,7%** *(≤ 15% ✅)* |
| | **Jumlah** | | **9.500.000** | **100%** |
| | **Rekap Sumber Dana** | Belmawa | **7.500.000** | *(Interval 5–8 jt ✅)* |
| | | Perguruan Tinggi | **2.000.000** | *(Maks 2 jt ✅)* |
| | | Instansi Lain | **0** | *(Maks 1 jt ✅)* |
| | | **Jumlah** | **9.500.000** | *(Maks 11 jt ✅)* |

> *Catatan proposal:* Hapus kolom "Cek Persen" saat dipindahkan ke dokumen Word proposal agar persis 4 kolom sesuai Tabel 4.1 resmi!

### B. Rincian Belmawa (Rp7.500.000 — Semua Item ≤ Rp1.000.000)

1. **Bahan Habis Pakai — Belmawa (Rp4.750.000):**
   - ESP32-S3 DevKit (Node + Gateway), 2 unit @Rp250.000 = **Rp500.000**
   - Sensor Geophone SM-24 (2 unit @Rp350.000) = **Rp700.000**
   - Transduser Piezoelektrik / *Contact Mic* + Modul ADC Audio I2S 24-bit (`PCM1808`) & modul pre-amp = **Rp450.000**
   - *Capacitive Soil Moisture* (2 unit) + IMU `MPU6050` (2 unit) = **Rp250.000**
   - Modul LoRa `SX1278` + Antena Eksternal (2 pasang) = **Rp350.000**
   - Panel Surya 20 Wp + *Solar Charge Controller* (1 set) = **Rp400.000**
   - Baterai Li-Ion 18650 / LiFePO4 + BMS + *Buck Converter* (1 set) = **Rp350.000**
   - Box *Enclosure Waterproof* IP65 + Kabel *Shielded* + Sirene Buzzer 12V & Lampu Strobo LED = **Rp450.000**
   - Material *Active Waveguide* (pipa baja tipis, kerikil halus, lem epoxy) = **Rp250.000**
   - Material *Testbed* kompak 1,2 m × 0,6 m × 0,6 m (dipecah agar < Rp1 juta/item):
     - Besi hollow rangka *testbed* = **Rp350.000**
     - Lembaran akrilik transparan sisi observasi = **Rp450.000**
     - Pompa mini, selang, nozzle *sprinkler* hujan buatan + tanah uji = **Rp250.000**
2. **Sewa dan Jasa — Belmawa (Rp900.000):**
   - Jasa cetak fabrikasi PCB *custom* node pihak ketiga = **Rp450.000**
   - Jasa pemotongan akrilik & pengelasan rangka *testbed* pihak ketiga = **Rp450.000**
3. **Transportasi Lokal — Belmawa (Rp1.050.000):**
   - Transportasi belanja komponen/material Surabaya, pengambilan sampel tanah uji, konsultasi validasi ahli geoteknik ITS / BPBD, dan uji jarak jangkau LoRa = **Rp1.050.000**
4. **Lain-lain — Belmawa (Rp800.000):**
   - Kuota internet tim (4 bulan × Rp100.000/bulan) = **Rp400.000**
   - Sewa VPS/Hosting & Domain *dashboard* (maks 6 bulan) = **Rp200.000**
   - Biaya *adsense* / iklan media sosial wajib (Instagram/TikTok) = **Rp200.000**
