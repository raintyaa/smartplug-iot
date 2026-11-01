# Presentasi Progres Proyek IoT: RANOVA Smart Plug

## Slide 1: Cover Proyek
### RANOVA Smart Plug IoT
**Sistem Stop Kontak Komersial Multi-Slot Terintegrasi Pembayaran QRIS dan Proteksi Suhu Otomatis**
* Mata Kuliah: Internet of Things (IoT)
* Dosen Pengampu: Suhardi, S.T., M.Eng.
* Anggota Tim:
  * Muhammad Zaki Rakha Bahy (H1051241066)
  * Reza Kurniawan (H1051241016)
* Komponen Utama: ESP32 DevKit V1, Relay 3-Slot, PZEM-004T, DHT22, EMQX Cloud MQTT, Laravel Dashboard
* Gambar: Title Logo.png

---

## Slide 2: Studi Kasus dan Latar Belakang Masalah
### Masalah Pengelolaan Energi di Fasilitas Publik
* **Monopoli Stop Kontak Publik:** Pengunjung kafe, warkop, dan ruang komunal kampus sering memakai stop kontak gratis dalam waktu lama untuk perangkat berdaya tinggi.
* **Beban Biaya Listrik Pemilik Usaha:** Pemilik tempat menanggung lonjakan tagihan listrik bulanan tanpa adanya sistem kompensasi biaya pemakaian daya per pengguna.
* **Risiko Kebakaran Akibat Panas Berlebih:** Stop kontak konvensional tidak memiliki pengukur suhu internal. Penggunaan beban berlebih berisiko memicu lelehan boks stop kontak dan korsleting listrik.
* **Ketiadaan Monitoring Energi:** Tidak tersedia data pemakaian daya nyata (Watt, Ampere, kWh) untuk memantau efisiensi perangkat yang tercolok.

---

## Slide 3: Ringkasan Solusi dan Nilai Unggul
### Stop Kontak Cerdas Pay-Per-Use dengan Proteksi Mandiri
* **Monetisasi Pengisian Daya Otomatis:** Pengguna membayar tarif sewa listrik menggunakan QRIS per kelipatan durasi tanpa memerlukan operator manual.
* **Proteksi Termal Aktif:** Sensor internal memantau suhu boks dan memutus arus darurat secara otomatis saat terdeteksi panas kritis.
* **Multi-Slot Mandiri:** Tiga stop kontak dapat beroperasi secara paralel dengan pencatatan waktu sewa dan daya masing-masing.
* **Transparansi Finansial:** Dashboard web mencatat kalkulasi keuntungan bersih dengan membandingkan pendapatan kotor terhadap tarif dasar listrik PLN.

---

## Slide 4: Komponen Hardware dan Fungsinya
### Spesifikasi Perangkat Keras dan Sensor
* **ESP32 DevKit V1 (30-Pin):** Mikrokontroler utama dual-core berbasis FreeRTOS yang mengelola logika pemutus relay, pembacaan sensor, dan koneksi jaringan.
* **Modul Relay 3-Slot (Active-Low):** Sakelar mekanik 220V AC independen pada GPIO 23, GPIO 19, dan GPIO 18 untuk memutus dan menyambung arus tiap stop kontak.
* **Sensor PZEM-004T v3.0 (UART2 RX16/TX17):** Mengukur parameter kelistrikan presisi tinggi meliputi tegangan (Volt), arus (Ampere), daya aktif (Watt), dan energi kumulatif (kWh).
* **Sensor DHT22 (GPIO 4):** Mengukur suhu internal (°C) dan kelembapan boks stop kontak untuk mendeteksi bahaya panas berlebih.
* **LCD 16x2 I2C (Alamat 0x27):** Menampilkan status slot, panduan scan QRIS, sisa waktu sewa, dan notifikasi alarm lokal.
* **Metal Push Button & LED Ring:** Tombol fisik pada GPIO 27, 14, 12 dengan cincin LED indikator pada GPIO 32, 33, 25.
* Gambar: Dokumentasi Hasil Sistem.jpeg

---

## Slide 5: Komponen Infrastruktur Cloud dan Jaringan
### Arsitektur Jaringan Cepat dan Tahan Gangguan
* **EMQX Cloud Serverless (MQTTS 8883 / WSS 8084):** Broker pesan terenkripsi TLS untuk pengiriman telemetri sensor dan penerimaan perintah aktivasi relay sub-detik (<50ms).
* **Vercel Serverless Function (Node.js):** Endpoint webhook otomatis yang menerima konfirmasi pembayaran sukses dari payment gateway Mayar secara realtime.
* **Firebase Realtime Database (RTDB):** Database cloud sinkronisasi status slot dan media penyimpanan cadangan (fallback) untuk menjamin aktivasi sewa.
* **Cloudflare Tunnel:** Menyediakan alamat HTTPS aman ke server lokal Laravel di laptop operator tanpa membuka port router jaringan.

---

## Slide 6: Diagram Blok Sistem
### Aliran Data dari Input Hingga Antarmuka Pengguna
* **Blok Masukan (Input Sensors & Controls):**
  * Tombol fisik pemilihan slot (GPIO 27, 14, 12).
  * Sensor kelistrikan PZEM-004T (Serial UART2).
  * Sensor suhu ruangan dan boks DHT22 (Digital GPIO 4).
* **Blok Pengendali Edge (Processing Unit):**
  * ESP32 Core 0: Task UI independen (refresh LCD, animasi LED, debounce tombol 35ms).
  * ESP32 Core 1: Komunikasi MQTT TLS, kalkulasi timer sewa, dan proteksi termal.
* **Blok Keluaran Fisik (Physical Output):**
  * Modul Relay 3-Slot Broco (Pengendali stop kontak 220V).
  * Layar LCD 16x2 karakter dan cincin LED ring indikator.
* **Blok Layanan Cloud & Antarmuka Web:**
  * Mayar QRIS Gateway -> Vercel Webhook -> EMQX Broker MQTT -> Web Dashboard Operator.

---

## Slide 7: Flowchart Simpel Cara Kerja Sistem
### Tahapan Siklus Transaksi Penjualan Energi
1. **Pemilihan Slot:** Pengguna menekan salah satu tombol fisik stop kontak yang berstatus SIAP.
2. **Permintaan Pembayaran:** ESP32 mengubah status slot menjadi WAITING_PAYMENT dan menampilkan panduan scan di LCD.
3. **Pembayaran Pelanggan:** Pelanggan memindai QRIS dinamis menggunakan aplikasi e-wallet atau mobile banking.
4. **Verifikasi Webhook:** Mayar mengirimkan notifikasi sukses ke fungsi serverless Vercel.
5. **Aktivasi Relay:** Vercel menerbitkan pesan MQTT START ke ESP32, relay menyala seketika, dan hitung mundur sewa berjalan.
6. **Pemutusan Otomatis:** Ketika durasi sewa mencapai 00:00, relay otomatis mati dan slot kembali ke status SIAP.

---

## Slide 8: Fitur Keamanan dan Logika Finansial
### Ketahanan Operasional dan Transparansi Biaya
* **Proteksi Termal Histeresis (Overheat Cutoff):**
  * Suhu boks >= 42.0°C mematikan seluruh relay seketika demi mencegah kebakaran.
  * Sisa durasi sewa dibekukan di memori sehingga hak sewa pelanggan tidak berkurang saat sistem mendingin.
  * Suhu turun < 37.0°C memicu pemulihan otomatis dan menyalakan kembali relay pelanggan.
* **Deteksi Steker Terputus (MQTT LWT):** Broker EMQX otomatis menandai status OFFLINE jika alat dicabut dari stop kontak induk.
* **Logika Konversi Tarif:** Rumus durasi sewa: Durasi = (Nominal Pembayaran / Rp1.000) * 15 Menit.
* **Kalkulasi Laba Bersih PLN:** Sistem mengalikan kWh terukur dengan tarif dasar PLN (Rp1.444,70/kWh) dan mengurangi pendapatan kotor untuk menyajikan laba bersih riil.

---

## Slide 9: Struktur Website Dashboard Operator
### Pusat Monitoring dan Pengendali Jarak Jauh
* **Arsitektur Dashboard:** Dibangun menggunakan Laravel 11 MVC dengan klien MQTT WebSocket untuk pembaruan data tanpa muat ulang halaman.
* **Kartu Status 3 Slot Stop Kontak:** Menampilkan indikator status (SIAP / AKTIF / MENUNGGU BAYAR / OFFLINE), hitung mundur waktu sewa, dan beban watt aktif.
* **Ringkasan Finansial Realtime:** Menampilkan total pendapatan QRIS harian, konsumsi total energi (kWh), estimasi tagihan PLN, dan margin laba bersih.
* **Telemetri Sensor Terpadu:** Menampilkan grafik live tegangan PLN, arus beban, daya aktif, dan suhu boks stop kontak.
* **Kontrol Kendali Operator:** Tombol manual bypass sewa untuk pengujian teknisi serta tombol darurat pemutus seluruh relay.
* Gambar: Tampilan Dashboard.png

---

## Slide 10: Dokumentasi Alat dan Hasil Pengujian
### Bukti Implementasi Prototipe Fisik dan Integrasi
* **Pengujian Transaksi Nyata:** Pembayaran uji coba menggunakan QRIS berhasil menyalakan relay stop kontak dalam jeda waktu sub-detik.
* **Pengujian Beban Kelistrikan:** Sensor PZEM-004T berhasil membaca daya pengisian laptop secara akurat pada tegangan 220V dan arus terukur stabil.
* **Pengujian Redundansi Jaringan:** Mekanisme Dual-Path berhasil mengaktifkan relay melalui data cadangan Firebase ketika koneksi MQTT mengalami fluktuasi sementara.
* **Ketahanan Boks Fisik:** Rangkaian kabel, relay aktif, dan modul display bekerja stabil di dalam wadah boks stop kontak.
* Gambar: Dokumentasi Hasil Sistem.jpeg

---

## Slide 11: Penutup
### Terima Kasih
**RANOVA Smart Plug IoT: Sistem Stop Kontak Cerdas Komersial Multi-Slot**
* Muhammad Zaki Rakha Bahy (H1051241066)
* Reza Kurniawan (H1051241016)
* Mata Kuliah: Internet of Things (IoT)
* Dosen Pengampu: Suhardi, S.T., M.Eng.
* Sesi Tanya Jawab dan Diskusi
