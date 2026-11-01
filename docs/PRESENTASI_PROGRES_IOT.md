# Presentasi Progres Proyek IoT: RANOVA Smart Plug

## Slide 1: Judul Proyek
### RANOVA Smart Plug
**Stasiun Pengisian Daya Mandiri 3 Slot Berbasis Pembayaran QRIS Dinamis dan Monitoring Energi Realtime**
* Mata Kuliah: Proyek IoT / Komputasi Tersebar
* Perangkat: Purwarupa Stasiun Pengisian Daya Publik 3 Stop Kontak
* Teknologi Utama: ESP32, EMQX Cloud MQTT, Vercel Serverless, Firebase RTDB, Laravel 11, MySQL

---

## Slide 2: Latar Belakang Masalah
### Masalah Pengisian Daya di Ruang Publik
* **Monopoli Stop Kontak Publik:** Fasilitas pengisian daya gratis di area kampus, kantin, dan perpustakaan sering dikuasai satu orang dalam durasi berjam-jam tanpa rotasi giliran.
* **Beban Biaya Operasional Pengelola:** Pemilik fasilitas menanggung tagihan listrik PLN tanpa pemasukan kompensasi yang seimbang (*tragedy of the commons*).
* **Risiko Kebakaran dan Panas Berlebih:** Penggunaan pengisi daya (*charger*) rusak atau beban berlebih berisiko memicu korsleting tanpa pengawasan operator.
* **Kebutuhan Sistem:** Diperlukan sistem stop kontak mandiri (*self-service*) berbayar yang membatasi durasi pemakaian listrik secara otomatis dan mengawasi konsumsi daya secara terpusat.

---

## Slide 3: Ringkasan Solusi
### Stasiun Pengisian Daya Cerdas RANOVA
* **3 Slot Stop Kontak Terisolasi:** Setiap stop kontak memiliki relai mekanik dan penghitung waktu sewa (*countdown timer*) yang bekerja independen.
* **Monetisasi QRIS Otomatis:** Pengguna membayar tarif sewa langsung melalui QRIS tanpa perlu mengunduh aplikasi seluler khusus.
* **Integrasi Sensor Industri:** Membaca tegangan (V), arus (A), daya nyata (W), dan akumulasi energi (kWh) menggunakan modul PZEM-004T, serta suhu kotak menggunakan sensor DHT22.
* **Konsol Operator Terpusat:** Dashboard web lokal menyajikan telemetri sensor, omset harian, estimasi biaya tagihan PLN, dan tombol pemutus darurat (*Emergency Shutdown*).

---

## Slide 4: Arsitektur Sistem Terintegrasi
### Aliran Data Tiga Lapisan
* **Lapisan Perangkat Keras (Fisik):**
  ESP32 membaca sensor PZEM-004T dan DHT22, mendeteksi tombol tekan fisik, mengendalikan layar LCD 20x4 I2C, serta memutus atau menghubungkan relai 220V AC.
* **Lapisan Jaringan dan Komputasi Awan (Cloud):**
  * EMQX Cloud Serverless Broker: Mengelola komunikasi data dua arah via protokol MQTT (MQTTS Port 8883 dan WebSocket Port 8084) dengan latensi eksekusi di bawah 50 milidetik.
  * Vercel Serverless Function: Menerima *callback webhook* dari *payment gateway* Mayar, menghitung durasi sewa, dan menerbitkan perintah aktivasi ke broker MQTT.
  * Firebase Realtime Database: Menyimpan konfigurasi tarif sewa dan menjadi jalur cadangan (*dual-path fallback*) status slot.
* **Lapisan Aplikasi Operator:**
  Aplikasi Laravel 11 dan database MySQL lokal untuk audit log transaksi, rekap finansial laba bersih, serta visualisasi grafik telemetri listrik.

---

## Slide 5: Spesifikasi Perangkat Keras (Hardware Layer)
### Komponen Elektronika dan Pengkabelan
* **Mikrokontroler ESP32 (38 Pin):**
  Menggunakan arsitektur Xtensa Dual-Core 240 MHz. Core 0 menjalankan tugas antarmuka LCD I2C, sedangkan Core 1 mengeksekusi logika relai, pembacaan sensor, dan komunikasi MQTT.
* **Sensor Daya PZEM-004T v3.0:**
  Terhubung ke pin UART serial hardware (GPIO 16 RX2 dan GPIO 17 TX2). Modul ini dipasang dengan trafo arus (donat CT 100A) pada kabel fasa utama untuk mengukur tegangan jala-jala 220V, arus beban, daya aktif, dan energi kumulatif.
* **Sensor Suhu dan Kelembapan DHT22:**
  Terhubung ke pin GPIO 4 untuk memantau suhu udara di dalam kotak stasiun secara berkala.
* **Modul Relai 3 Saluran 5V Active-LOW:**
  Terhubung ke GPIO 18, 19, dan 21. Memutus dan menyambung jalur fasa 220V AC menuju masing-masing stop kontak Broco Inbow.
* **Tombol Tekan Logam 16mm dengan Cincin LED:**
  Tiga tombol fisik terhubung ke GPIO 27, 14, dan 12 dengan *internal pull-up* dan filter *software debounce* 50 milidetik. Cincin LED terhubung ke GPIO 25, 26, dan 33 sebagai penanda visual status aktif masing-masing slot.
* **Power Supply Switching AC-DC 5V 3A:**
  Menurunkan tegangan jala-jala 220V AC ke 5V DC untuk mencatu daya mikrokontroler ESP32, modul relai, sensor, dan lampu indikator tombol.

---

## Slide 6: Infrastruktur Perangkat Lunak dan Cloud
### Peran Masing-Masing Komponen Backend
* **EMQX Cloud Serverless (MQTT Broker):**
  Bertindak sebagai pusat pengiriman pesan asinkron. Mengirimkan telemetri sensor dari ESP32 ke dashboard setiap 3 detik, meneruskan status slot, serta mengantarkan perintah menyalakan relai dari *webhook* ke alat dalam hitungan milidetik.
* **Vercel Serverless Function (Node.js):**
  Menjadi *endpoint webhook* publik untuk memproses notifikasi pembayaran sukses dari gerbang pembayaran Mayar QRIS secara otomatis tanpa perlu server yang menyala terus-menerus.
* **Firebase Realtime Database (Google Cloud):**
  Menyimpan konfigurasi tarif dinamis yang diatur operator dan sinkronisasi status slot. Jika koneksi MQTT mengalami gangguan sesaat, ESP32 membaca Firebase sebagai jalur cadangan.
* **Laravel 11 dan MySQL (Laragon Localhost):**
  Menyediakan antarmuka dashboard admin yang ringan dan cepat. Mengolah rekaman energi dari PZEM untuk menghitung selisih pendapatan kotor dengan tarif dasar listrik PLN (Rp 1.444,70 / kWh) menjadi laba bersih operasional.

---

## Slide 7: Alur Cara Kerja Sistem (End-to-End Workflow)
### Siklus Transaksi Pengisian Daya
1. **Pilihan Slot oleh Pengguna:**
   Pengguna menekan tombol fisik slot 1, 2, atau 3. Status slot berubah menjadi `WAITING_PAYMENT`.
2. **Penguncian Seleksi (*Mutex Lock*):**
   Tombol slot lain terkunci sementara selama 5 menit agar transaksi tidak tumpang tindih. Layar LCD menampilkan hitung mundur batas waktu pembayaran.
3. **Pembayaran QRIS:**
   Pengguna memindai QRIS statis yang terpasang di kotak menggunakan e-wallet atau mobile banking apa saja.
4. **Verifikasi Pembayaran via Webhook:**
   Server Mayar mendeteksi dana masuk, lalu mengirim payload HTTP POST ke Vercel Serverless Function.
5. **Kalkulasi Durasi Sewa:**
   Vercel mengambil konfigurasi tarif dari Firebase, menghitung durasi waktu sesuai nominal pembayaran, lalu menerbitkan perintah `START` ke topik MQTT `ranova/device_001/command`.
6. **Aktivasi Beban Listrik:**
   ESP32 menerima pesan MQTT, menyalakan relai beban fisik seketika, mengaktifkan cincin LED tombol, dan memulai hitung mundur sewa. Kunci seleksi terbuka sehingga slot lain dapat disewa pengguna kedua.
7. **Penyelesaian Sesi Sewa:**
   Saat waktu habis, relai mati otomatis dan slot kembali ke status `STANDBY`. Pengguna juga dapat menekan kembali tombol fisik sebelum waktu habis untuk mematikan sewa lebih awal (*early stop*).

---

## Slide 8: Formula Perhitungan Durasi dan Finansial
### Logika Tarif Dinamis dan Laba Bersih
* **Perhitungan Durasi Sewa:**
  $$\text{Durasi (detik)} = \left\lfloor \frac{\text{Nominal Bayar}}{\text{Tarif Dasar}} \right\rfloor \times \text{Durasi Dasar (detik)}$$
  Dengan konfigurasi standar Rp 1.000 = 15 Menit (900 detik):
  * Pembayaran Rp 1.000 mendapatkan durasi 15 menit.
  * Pembayaran Rp 2.000 mendapatkan durasi 30 menit.
  * Pembayaran Rp 10.000 mendapatkan durasi 150 menit (2 jam 30 menit).
* **Perhitungan Biaya Listrik PLN:**
  $$\text{Biaya PLN} = \text{Energi Terpakai (kWh)} \times \text{Tarif PLN (Rp 1.444,70)}$$
* **Perhitungan Laba Bersih Operasional:**
  $$\text{Laba Bersih} = \text{Total Pendapatan QRIS} - \text{Biaya Listrik PLN}$$

---

## Slide 9: Fitur Keamanan dan Keandalan Sistem
### Proteksi Kegagalan di Tingkat Hardware dan Jaringan
* **Proteksi Termal Histeresis (Overheat Safeguard):**
  Jika sensor DHT22 membaca suhu dalam kotak mencapai $\ge 42^\circ\text{C}$, seluruh relai dimatikan otomatis untuk mendinginkan perangkat dan sisa durasi sewa dibekukan sementara. Relai menyala kembali setelah suhu turun di bawah $37^\circ\text{C}$.
* **Deteksi Steker Terputus (*Last Will and Testament*):**
  Broker MQTT EMQX memonitor status koneksi soket TCP perangkat. Jika kabel colokan utama dicabut mendadak, broker langsung menyiarkan status `offline` ke web dashboard.
* **Redundansi Jalur Ganda (*Dual-Path Fallback*):**
  ESP32 mengecek instruksi aktivasi melalui jalur utama MQTT dan jalur cadangan Firebase RTDB. Jika salah satu koneksi terhambat, slot tetap aktif saat pembayaran terkonfirmasi.
* **Pemberhentian Darurat (*Emergency Shutdown*):**
  Operator dapat menonaktifkan seluruh relai stasiun seketika dari dashboard web jika terdeteksi lonjakan arus atau anomali listrik.

---

## Slide 10: Status Progres dan Rencana Lanjutan
### Capaian Proyek Saat Ini
* **Perangkat Keras:** Perakitan kotak stasiun, pengkabelan tegangan tinggi 220V, modul relai, sensor PZEM-004T, sensor DHT22, dan tombol logam selesai 100%.
* **Konektivitas dan Backend:** Integrasi broker EMQX Cloud MQTT, serverless webhook Vercel, dan sinkronisasi Firebase RTDB selesai 100%.
* **Antarmuka Operator:** Web dashboard Laravel 11 selesai 100% dengan waktu render awal di bawah 30 milidetik dan pembaruan telemetri realtime.
* **Agenda Pengujian Lanjutan:**
  * Uji ketahanan suhu kotak saat 3 stop kontak dibebani perangkat laptop secara simultan selama 2 jam.
  * Evaluasi kestabilan koneksi internet mikrokontroler saat menggunakan jaringan publik kampus.
