# RANOVA Smart Plug — Sistem Stop Kontak Cerdas Multi-Slot Berbasis ESP32, QRIS, dan Hybrid MQTT

Proyek akhir mata kuliah **Internet of Things (Semester 5)** untuk otomatisasi dan monetisasi stop kontak listrik komersial 3-slot berbasis mikrokontroler **ESP32 (FreeRTOS Dual-Core)**, integrasi pembayaran **QRIS Mayar**, arsitektur komunikasi **Hybrid Full-MQTT (EMQX Cloud TLS/WSS) + Firebase RTDB Fallback**, proteksi suhu otomatis, dan **Web Dashboard Operator Laravel (Offline-First)**.

* **Mata Kuliah:** Internet of Things (IoT) — Semester 5
* **Dosen Pengampu:** Suhardi, S.T., M.Eng.
* **Tim Pengembang:**
  * Muhammad Zaki Rakha Bahy (`H1051241066`)
  * Reza Kurniawan (`H1051241016`)

---

## Ringkasan Komponen dan Hasil Proyek (Deliverables)

Seluruh luaran yang dibangun dan terintegrasi dalam proyek ini mencakup:

1. **Prototipe Hardware Smart Plug 3-Slot:** Stasiun pengisian daya fisik berbasis ESP32 DevKit V1, modul relay 4-channel (3 aktif + 1 spare), 3 tombol metal 16mm dengan LED ring indikator, LCD 16x2 I2C, sensor daya PZEM-004T v3.0, sensor suhu DHT22, dan 3 stop kontak Broco Inbow dalam casing enclosure vertikal.
2. **Firmware ESP32 Dual-Core FreeRTOS ([`firmware/smartplug_3slot/smartplug_3slot.ino`](firmware/smartplug_3slot/smartplug_3slot.ino)):** Mengelola antarmuka lokal pada Core 0 (LCD, LED, software debounce 50 ms) dan komunikasi jaringan, sensor, timer sewa, serta proteksi termal pada Core 1.
3. **Cloud Serverless Webhook ([`api/webhook.js`](api/webhook.js)):** Endpoint Node.js di Vercel untuk menerima callback pembayaran QRIS Mayar, menghitung durasi sewa dari tarif dinamis, mengirim perintah `START` via EMQX MQTT dalam hitungan sub-detik, dan mencatat histori transaksi ke Firebase RTDB.
4. **Web Dashboard Operator ([`ranova-dashboard/`](ranova-dashboard/)):** Aplikasi Laravel 13 + MySQL + MQTT WebSocket (`mqtt.min.js`) dengan autentikasi login operator, monitoring realtime 3 slot, grafik telemetri sensor (Chart.js), kontrol manual bypass kontinu dan emergency shutdown, riwayat transaksi, laporan laba bersih terhadap tarif PLN, pengaturan tarif dinamis, serta seluruh aset frontend dilokalkan (*offline-first*) di `public/vendor/`.
5. **Launcher Server & Akses Jarak Jauh ([`ranova.bat`](ranova.bat)):** Script interaktif untuk menjalankan dashboard secara lokal (`http://127.0.0.1:8000/login`) maupun publik terenkripsi HTTPS menggunakan **Cloudflare Tunnel** (`trycloudflare.com`).
6. **Landing Page Portofolio Web ([`index.html`](index.html) & [`web/`](web/)):** Halaman web statis di GitHub Pages (`https://raintyaa.github.io/smartplug-iot/`) yang menampilkan spesifikasi sistem, model tarif, alur kerja, dan simulasi interaktif kondisi Smart Plug.
7. **Materi Presentasi Final (PPT 11 Slide):** Outline presentasi final pada [`docs/PRESENTASI_FINAL_RANOVA.md`](docs/PRESENTASI_FINAL_RANOVA.md), paket slide presentasi 16:9, serta aset visual (`docs/Title Logo.png` dan `docs/RANOVA QRIS.png`).
8. **Dokumentasi Teknis & Diagram Interaktif ([`docs/`](docs/)):** Diagram arsitektur, sequence transaksi, dan state machine interaktif berbasis HTML mandiri (`docs/diagrams/`), panduan wiring fisik (`docs/WIRING_GUIDE.md`), spesifikasi state machine (`docs/SYSTEM_LOGIC.md`), panduan server lokal (`docs/PANDUAN_LOCAL_SERVER.md`), catatan integrasi (`docs/INTEGRATION_LOG_AND_TROUBLESHOOTING.md`), dan laporan audit operasional (`docs/SYSTEM_AUDIT_REPORT.md`).

---

## Arsitektur Sistem Final (Hybrid Full-MQTT + Dual-Path Fallback)

Sistem menggunakan arsitektur **Hybrid Full-MQTT** sebagai jalur kontrol dan telemetri utama berlatensi rendah, dikombinasikan dengan **Firebase Realtime Database (RTDB)** sebagai penyimpan histori transaksi, konfigurasi tarif dinamis, serta jalur redundansi (*fallback*):

```text
[Tombol Fisik / Sensor PZEM & DHT22]
                │
                ▼
     [ESP32 DevKit V1 — FreeRTOS]
      ├── Core 0: LCD 16x2 I2C, LED Ring, Software Debounce 50ms
      └── Core 1: MQTT TLS (8883), Sensor Loop, Timer, Thermal Hysteresis
                │                              ▲
                │ MQTTS TLS (8883)             │ HTTP Fallback & Sync
                ▼                              ▼
    [EMQX Cloud Serverless Broker]    [Firebase Realtime Database]
      ├── ranova/device_001/status (LWT)       ▲
      ├── ranova/device_001/telemetry          │ Audit, Tarif Dinamis & Histori
      ├── ranova/device_001/selection          │
      └── ranova/device_001/command ◄── [Vercel Serverless Webhook (api/webhook.js)]
                │                                        ▲
                │ WSS (8084)                             │ HTTP POST Callback
                ▼                                        │
 [Web Dashboard Operator — Laravel 13]        [Mayar QRIS Payment Gateway]
  ├── MySQL (XAMPP) & Offline Vendor Assets              ▲
  └── Cloudflare Tunnel (ranova.bat)                     │ Scan QRIS (E-Wallet / m-Banking)
                                                    [Pengguna]
```

### Topik MQTT (`EMQX Cloud Serverless`)
| Topik | Arah | Fungsi |
|---|---|---|
| `ranova/device_001/status` | ESP32 -> Broker -> Dashboard | Status online/offline perangkat dengan **Last Will & Testament (LWT)** untuk mendeteksi steker dicabut seketika |
| `ranova/device_001/telemetry` | ESP32 -> Broker -> Dashboard | Streaming realtime tegangan (V), arus (A), daya (W), energi (kWh), suhu (°C), kelembaban (%), dan status 3 slot setiap 3 detik |
| `ranova/device_001/selection` | ESP32 -> Broker (Retained) | Mencatat slot yang sedang menunggu pembayaran (`WAITING_PAYMENT`) saat tombol ditekan |
| `ranova/device_001/command` | Webhook / Dashboard -> ESP32 | Perintah downlink `START` (sewa otomatis atau admin bypass kontinu), `STOP` per slot, dan `EMERGENCY_STOP` |

---

## Alur Interaksi Pengguna & Pembayaran QRIS Dinamis

Sistem dirancang dengan alur *Physical-to-Digital* yang otomatis dan teruji secara end-to-end dengan **Mayar Payment Gateway (Mayar.id)**:

1. **Pilih Slot (Tombol Fisik):** Pengguna menekan salah satu dari 3 tombol metal di alat (Slot 1, 2, atau 3) yang berstatus `STANDBY`.
2. **Indikasi Lokal & Lock Transaksi:**
   * Lampu LED ring tombol terpilih mulai **berkedip** (interval 400 ms) dan tombol slot lain dikunci sementara (*mutex*) hingga pembayaran selesai, dibatalkan, atau melewati batas waktu 5 menit (`300 detik`).
   * LCD 16x2 menampilkan nomor slot terpilih dan instruksi pemindaian QRIS.
   * ESP32 mengirim status `WAITING_PAYMENT` ke topik retained MQTT (`ranova/device_001/selection`) dan menyinkronkannya ke Firebase RTDB (`system/active_selection`).
3. **Scan & Bayar QRIS:** Pengguna memindai stiker QRIS resmi Mayar pada bodi alat melalui m-banking atau e-wallet, lalu menginput nominal sesuai durasi yang diinginkan (default kelipatan Rp 1.000 = 15 menit, dapat diubah dari menu Pengaturan Dashboard).
4. **Verifikasi Webhook & Aktivasi Sub-Detik:**
   * Mayar mengirim HTTP POST webhook ke Vercel Serverless Function (`api/webhook.js`).
   * Webhook membaca konfigurasi tarif dinamis di Firebase (`config/pricing`), menghitung durasi sewa, dan langsung mem-publish perintah `START` ke topik `ranova/device_001/command` di broker EMQX.
   * Webhook juga mencatat status `ACTIVE` dan histori transaksi ke Firebase RTDB (sekaligus berfungsi sebagai *dual-path fallback* apabila koneksi MQTT pada ESP32 mengalami fluktuasi sementara).
5. **Relay ON & Monitoring Realtime:**
   * ESP32 menyalakan relay stop kontak terpilih secara instan, mengubah LED ring menjadi menyala solid, dan menampilkan konfirmasi sukses di LCD selama 3,5 detik.
   * Dashboard operator memperbarui status slot, hitung mundur waktu sewa, grafik daya listrik, dan ringkasan finansial secara langsung melalui koneksi WebSocket MQTT (`WSS 8084`) tanpa muat ulang halaman.
6. **Penghentian Otomatis / Manual:**
   * Saat durasi habis atau pengguna menekan tombol fisik slot aktif untuk *early stop* (debounce software 50 ms), relay langsung dimatikan dan status kembali ke `STANDBY`.
   * Operator juga dapat mengaktifkan **Mode Manual Bypass Kontinu** (`duration == 0`, tanpa batas waktu), mematikan slot tertentu, atau memicu **Emergency Shutdown** dari dashboard.

---

## Pemetaan Protokol Komunikasi

| Lapisan (Layer) | Protokol | Implementasi pada Sistem |
|---|---|---|
| **Hardware Bus** | **UART (Serial2)** | Komunikasi Modbus RTU sensor daya PZEM-004T (`GPIO 16/17`, 9600 bps) |
| | **I2C (Wire)** | Komunikasi display LCD 16x2 (`GPIO 21` SDA, `GPIO 22` SCL, alamat `0x27`) |
| | **1-Wire Digital** | Pembacaan sensor suhu & kelembaban DHT22 (`GPIO 4`) |
| **Wireless LAN** | **IEEE 802.11 b/g/n** | Koneksi Wi-Fi 2.4 GHz ESP32 ke internet |
| **Messaging & Realtime** | **MQTTS (TLS 8883)** | Komunikasi terenkripsi ESP32 & Vercel Webhook ke broker EMQX Cloud |
| | **MQTT over WSS (8084)** | Streaming telemetri dan kontrol dua arah pada Web Dashboard Operator |
| **Cloud & Web** | **HTTPS (TLS/SSL)** | Komunikasi webhook Mayar, Firebase RTDB fallback, dan Cloudflare Tunnel |
| | **REST API & Webhook** | Callback pembayaran Mayar ke Vercel Serverless Function dan sinkronisasi RTDB |

---

## Spesifikasi Hardware & Enclosure

### Hardware Utama
* **Mikrokontroler:** ESP32 DevKit V1 30-Pin (Dual-Core FreeRTOS, Wi-Fi 2.4 GHz)
* **Aktuator:** Modul Relay 4-Channel 5V Optocoupler (Active-LOW: 3 channel stop kontak + 1 channel spare)
* **Sensor Daya Listrik:** **PZEM-004T v3.0 100A** dengan Koil CT (mengukur Tegangan V, Arus A, Daya W, Energi kWh, Frekuensi Hz, Power Factor)
* **Sensor Suhu & Kelembaban:** **DHT22 Modul 3-Pin** (proteksi termal histeresis `>= 42°C` pause, `< 37°C` auto-recovery)
* **Antarmuka Tombol & Indikator:** 3 unit **Metal Push Button 16mm Momentary 5V LED Ring**
* **Display Lokal:** Modul LCD 16x2 Karakter dengan I2C Backpack (`PCF8574`, alamat `0x27`)
* **Catu Daya DC:** Switching Power Supply 5V (3A - 5A)

### Kelistrikan AC 220V & Pengaman
* **Stop Kontak:** 3 unit **Broco Alleg C154-11 Inbow Flush-Mount (80 x 80 mm)** dengan pin Ground
* **Steker Listrik:** 1 unit **Steker Arde Bulat Dutron DV-SAB-01 (10A/16A 250V SNI)**
* **Kabel Daya AC:** **NYMHY 3x1.5mm²** (Fasa/Coklat, Netral/Biru, Ground/Kuning-Hijau)
* **Pengaman & Distribusi:** Fuse Holder Panel Mount + Sekring Kaca AC 5A/10A, WAGO Connector, Cable Gland PG13.5

### Casing & Enclosure
* **Material & Dimensi:** Plywood/Triplek 9–12 mm, dimensi `~220 x 300 x 100 mm` orientasi vertikal dengan akses panel belakang untuk maintenance.
* **Layout Panel Depan:** Kolom kiri berisi LCD 16x2 (atas), 3 tombol metal 16mm (tengah), dan stiker QRIS (bawah); kolom kanan berisi 3 stop kontak Broco tersusun vertikal (Slot 1–3).

---

## Pemetaan Pin GPIO ESP32

> **Panduan Wiring Lengkap:** Lihat [**`docs/WIRING_GUIDE.md`**](docs/WIRING_GUIDE.md) untuk detail Common Ground (WAGO), sambungan tombol metal, jalur AC 220V, dan keselamatan perakitan.

| Komponen | Pin Modul | Pin ESP32 | Keterangan |
|---|---|---|---|
| **LCD 16x2 I2C** | SDA / SCL | `GPIO 21` / `GPIO 22` | Jalur I2C Display (`0x27`) |
| **Relay 4-Channel** | IN1 / IN2 / IN3 / IN4 | `GPIO 23` / `19` / `18` / `26` | Slot 1, 2, 3 & Spare (Active-LOW) |
| **Sensor PZEM-004T** | TX / RX | `GPIO 16` (RX2) / `GPIO 17` (TX2) | Serial UART2 (9600 bps) |
| **Sensor DHT22** | DATA / OUT | `GPIO 4` | 1-Wire Digital Suhu & Kelembaban |
| **Tombol Metal 16mm** | NO (Slot 1 / 2 / 3) | `GPIO 27` / `14` / `12` | Input Pull-Up Internal (Debounce 50 ms) |
| **LED Ring Tombol** | LED+ (Slot 1 / 2 / 3) | `GPIO 32` / `33` / `25` | Indikator Status Slot |

*Total pin terpakai: 15 pin GPIO.*

---

## Sistem Proteksi Otomatis & Analisis Finansial

### Proteksi Keselamatan (Closed-Loop Safety)
| Skenario | Pemicu | Aksi Sistem |
|---|---|---|
| **Timer Habis** | Durasi sewa pengguna mencapai `00:00` | Relay mati otomatis, slot kembali ke `STANDBY` |
| **Proteksi Termal Histeresis** | Suhu internal box `>= 42.0°C` (DHT22) | Seluruh relay diputus seketika (`PAUSED_OVERHEAT`), **sisa durasi sewa dibekukan**, lalu pulih otomatis (`AUTO RECOVERY`) ketika suhu turun `< 37.0°C` |
| **Deteksi Perangkat Offline** | Steker utama tercabut / kehilangan daya | Broker EMQX menerbitkan payload **MQTT LWT** `OFFLINE` dan dashboard menandai perangkat offline seketika |
| **Peringatan Tanpa Beban (Idle)** | Slot aktif dengan beban daya `< 2.0 W` (PZEM-004T) | Notifikasi visual status *idle / unplugged* pada dashboard operator |
| **Emergency Shutdown** | Tombol darurat ditekan dari dashboard operator | Memutus seluruh relay secara bersamaan melalui perintah MQTT `EMERGENCY_STOP` |

### Analisis Biaya & Keuntungan (Dashboard Operator)
Sensor PZEM-004T mengukur energi kumulatif (kWh) sehingga dashboard menghitung otomatis:
* **Biaya Listrik PLN:** `kWh terpakai × Rp 1.444,70/kWh`
* **Total Pendapatan:** Akumulasi seluruh transaksi QRIS terverifikasi
* **Laba Bersih:** `Total Pendapatan − Estimasi Biaya Listrik PLN`

---

## Struktur Direktori Repository

```text
smartplug-iot/
├── api/
│   └── webhook.js                  # Vercel Serverless Webhook (Mayar QRIS -> EMQX MQTT + Firebase RTDB)
├── docs/
│   ├── diagrams/                   # Diagram arsitektur, sequence, dan state machine interaktif (HTML)
│   ├── INTEGRATION_LOG_AND_TROUBLESHOOTING.md
│   ├── PANDUAN_LOCAL_SERVER.md     # Panduan menjalankan Laravel dashboard & Cloudflare Tunnel
│   ├── PRESENTASI_FINAL_RANOVA.md  # Outline materi presentasi final (11 slide)
│   ├── RANOVA QRIS.png             # Master QRIS merchant Mayar
│   ├── SYSTEM_AUDIT_REPORT.md      # Laporan audit operasional sistem
│   ├── SYSTEM_LOGIC.md             # Dokumentasi state machine & aturan proteksi
│   ├── Title Logo.png              # Aset logo presentasi
│   └── WIRING_GUIDE.md             # Panduan lengkap perakitan & kelistrikan
├── firmware/
│   └── smartplug_3slot/            # Firmware final ESP32 (FreeRTOS Dual-Core + Full-MQTT + Firebase fallback)
├── ranova-dashboard/               # Web Dashboard Operator (Laravel 13, MySQL, MQTT.js, aset offline-first)
├── web/                            # Landing page portofolio & simulasi interaktif (GitHub Pages)
├── index.html                      # Entry point redirect ke web/ untuk GitHub Pages
├── package.json                    # Dependencies Node.js untuk Vercel Webhook
└── ranova.bat                      # Launcher interaktif server lokal & Cloudflare Tunnel
```

Untuk panduan menjalankan Web Dashboard Operator secara lokal maupun online via Cloudflare Tunnel, lihat [**`docs/PANDUAN_LOCAL_SERVER.md`**](docs/PANDUAN_LOCAL_SERVER.md) atau jalankan [`ranova.bat`](ranova.bat).

---

## Roadmap Pelaksanaan Proyek — SELESAI 100%

- [x] **Fase 1: Riset, Perancangan Arsitektur & Landing Page Portofolio**
  - [x] Finalisasi desain sistem 3-slot Smart Plug berbayar QRIS dan spesifikasi hardware (ESP32, PZEM-004T, DHT22, Relay 4-Ch, 3 Tombol Metal LED Ring, LCD 16x2).
  - [x] Pembuatan dan publikasi landing page portofolio & registrasi merchant di GitHub Pages (`https://raintyaa.github.io/smartplug-iot/`).
- [x] **Fase 2: Infrastruktur Cloud, Webhook QRIS & Simulasi**
  - [x] Setup Firebase Realtime Database, broker EMQX Cloud Serverless, serta integrasi Mayar QRIS -> Vercel Serverless Webhook (`api/webhook.js`).
  - [x] Simulasi awal logika multi-slot dan pengadaan komponen hardware sesuai BOM.
- [x] **Fase 3: Pengujian Hardware Bertahap (Incremental Bring-Up)**
  - [x] Verifikasi LCD 16x2 I2C (`0x27`), tombol metal 16mm + LED ring, relay Active-LOW, sensor DHT22, sensor PZEM-004T, serta uji beban AC 220V nyata (charger laptop).
  - [x] Uji terpadu 3 slot berjalan simultan dengan transaksi QRIS nyata.
- [x] **Fase 4: Firmware Produksi Hybrid Full-MQTT & Proteksi Keselamatan**
  - [x] Implementasi FreeRTOS dual-core pada `smartplug_3slot.ino` (Core 0 UI & debounce 50 ms; Core 1 MQTT TLS, sensor, timer, dan fallback Firebase).
  - [x] Implementasi proteksi termal histeresis (`>= 42°C` pause & bekukan durasi, `< 37°C` auto-recovery), MQTT LWT deteksi offline, dan mode admin bypass kontinu.
- [x] **Fase 5: Web Dashboard Operator Laravel (Offline-First) & Cloudflare Tunnel**
  - [x] Pembangunan aplikasi dashboard operator Laravel 13 + MySQL (`ranova-dashboard`) lengkap dengan login operator, telemetri MQTT WebSocket, grafik sensor, riwayat transaksi, laporan finansial laba bersih, dan pengaturan tarif dinamis.
  - [x] Lokalisasi seluruh aset frontend (`Tailwind CSS`, `Font Awesome`, `Chart.js`, `MQTT.js`, font lokal) ke `public/vendor/` serta integrasi launcher `ranova.bat` dengan Cloudflare Tunnel.
- [x] **Fase 6: Perakitan Enclosure & Pengujian Sistem Menyeluruh**
  - [x] Perakitan seluruh modul dan jalur AC 220V + pengaman sekring ke dalam casing enclosure kayu vertikal.
  - [x] Verifikasi operasional end-to-end seluruh fitur hardware, webhook, dan dashboard operator.
- [x] **Fase 7: Dokumentasi Teknis, Diagram Interaktif & Presentasi Final**
  - [x] Penyusunan dokumentasi teknis dan diagram interaktif Archify pada direktori `docs/`.
  - [x] Penyusunan materi presentasi final (PPT 11 slide) dan demonstrasi proyek akhir mata kuliah Internet of Things.
