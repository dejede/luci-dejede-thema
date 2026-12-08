# luci-dejede-thema

Tema LuCI pastel ringan untuk OpenWrt, dilengkapi **Dashboard monitor multi-WAN**, **panel Status dengan grafik kecepatan real-time**, dan **bot Telegram** untuk memantau serta mengendalikan router dari jauh.

- Versi: `3.9`
- Arsitektur: `all`
- Format paket: `.ipk` (OpenWrt 24.x ke bawah, opkg) dan `.apk` (OpenWrt 25.x, apk)
- Lisensi: Apache-2.0

## Screenshot

| Dashboard | Panel Status |
|---|---|
| ![Dashboard](docs/screenshots/dashboard.png) | ![Panel Status](docs/screenshots/status-panel.png) |

| Monitor multi-WAN | Perangkat online |
|---|---|
| ![Monitor WAN](docs/screenshots/wan-monitor.png) | ![Perangkat online](docs/screenshots/clients.png) |

| Bot Telegram | Skin Sketsa 3D |
|---|---|
| ![Bot Telegram](docs/screenshots/telegram-bot.png) | ![Sketsa 3D](docs/screenshots/skin-sketch3d.png) |

| Mode gelap | Halaman login |
|---|---|
| ![Mode gelap](docs/screenshots/dark-mode.png) | ![Login](docs/screenshots/login.png) |

## Keunggulan

### Dashboard multi-WAN (load balance)
- Menu **Dashboard** menjadi halaman pertama setelah login (Status > Dashboard).
- Memantau beberapa WAN sekaligus (WAN1, WAN2, WAN3, dst.) dengan status online/offline, latensi, dan lama waktu status.
- Status WAN diambil dari **mwan3** (track_ip, reliability, down/up count), sehingga cocok untuk setup load balance dan failover. Bila mwan3 tidak terpasang, otomatis memakai ping sebagai cadangan.
- Tombol reset WAN: menjalankan `ifup` pada interface WAN dan me-restart mwan3.
- Gauge unduh/unggah per WAN, suhu per band WiFi (2.4G/5G), CPU, RAM, dan jumlah perangkat online.

### Monitoring Status dengan grafik kecepatan
- Panel di halaman **Status > Overview**: System Overview, System Load & Health, dua kartu kecepatan (Download dan Upload) dengan gauge, serta grafik trafik real-time.
- Statistik RX, TX, Peak, Avg, dan total trafik.
- Polling tiap 2 detik, kecepatan dihitung rata-rata 4 detik (anti putus-putus), riwayat grafik 3 menit.
- Mendukung agregasi beberapa uplink, dengan mode trafik LAN atau uplink (WAN/modem).
- Hemat CPU: polling berhenti saat tab tidak terlihat.

### Bot Telegram
- Notifikasi otomatis: WAN terputus/pulih (beserta lama putus dan jalur yang masih aktif), perangkat masuk/keluar, suhu atau RAM tinggi, serta router menyala.
- Deteksi boot: membedakan restart normal, reboot manual, dan kemungkinan mati lampu/crash (dengan perkiraan lama mati).
- Pesan yang gagal terkirim diantre dan dikirim ulang saat internet pulih.
- Laporan harian pada jam yang dipilih.
- Hanya menerima perintah dari Chat ID yang diizinkan.

Perintah bot:

| Perintah | Fungsi |
|---|---|
| `/status` atau `/wan` | Ringkasan uptime, RAM, load, dan status tiap WAN |
| `/clients` | Daftar perangkat online (nama, IP, WiFi/kabel) |
| `/log` | 10 riwayat kejadian terakhir |
| `/ping` | Cek router aktif |
| `/reset` | Restart WAN dan mwan3 |
| `/ledon` `/ledoff` | Nyalakan/matikan LED |
| `/reboot` `/poweroff` | Butuh konfirmasi `/confirm` dalam 30 detik |

### Nama router otomatis
- Nama router di dashboard dan bot Telegram otomatis mengikuti **hostname** router.
- Bisa diganti manual lewat kolom **Nama router** di tab Pengaturan.

### Tema
- Tema LuCI pastel ringan, responsif untuk mobile, dengan mode terang dan gelap.
- Shortcut aplikasi di sidebar.
- Beberapa skin, termasuk **Sketsa 3D** (garis tebal-tipis, stabilo berwarna, arsiran pada tombol).
- Set ikon ikut dalam paket.

## Instalasi

Salin paket ke `/tmp` di router (WinSCP atau scp), lalu jalankan sesuai versi OpenWrt Anda:

```sh
# OpenWrt 24.x ke bawah (opkg)
opkg install /tmp/luci-dejede-thema_3.9-r20261208_all.ipk

# OpenWrt 25.x (apk, paket tanpa tanda tangan)
apk add --allow-untrusted /tmp/luci-dejede-thema-3.9-r20261208.apk

rm -rf /tmp/luci-*
```

Setelah terpasang, buka LuCI lalu pilih tema **dejede** di System > System > Language and Style.

> Paket `.apk` belum banyak diuji. Coba dulu di satu perangkat OpenWrt 25.x sebelum dipakai luas.

## Konfigurasi Telegram

1. Buat bot lewat @BotFather dan salin token.
2. Dapatkan Chat ID Anda.
3. Buka Status > Dashboard > tab Pengaturan, isi **Token bot** dan **Chat ID**.
4. Atur WAN (nama, device, target ping, interface mwan3), interval, serta batas suhu dan RAM.
5. Tekan tombol tes untuk memastikan pesan masuk.

File konfigurasi: `/etc/config/dejede` (opsi utama: `interval`, `fail_count`, `heartbeat`, `temp_max`, `ram_max`, `leds`, `notify_*`, `daily_report`).
