<div align="center">

<img src="./assets/brand_banner.png" alt="Maul FiveM Boost Banner" width="380" />

# Maul FiveM Boost

**Aplikasi Optimasi Windows & FiveM Manager Terpadu + Web Storefront & Portal Admin**

![Version](https://img.shields.io/badge/Version-v1.6.1-dc2626?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-18181b?style=for-the-badge&logo=windows)
![Desktop](https://img.shields.io/badge/Desktop-Electron%20%2B%20React%20%2B%20TypeScript-2563eb?style=for-the-badge&logo=electron)
![Web](https://img.shields.io/badge/Web-Next.js%2015%20%2B%20Tailwind%20v4-000000?style=for-the-badge&logo=nextdotjs)
![Backend](https://img.shields.io/badge/Backend-Supabase%20%2B%20Discord%20API-16a34a?style=for-the-badge&logo=supabase)

[Download Rilis Terbaru](https://github.com/Notkizzyy/maul-fivem-boost-releasesv/releases) ·
[Web Storefront & Pratinjau](https://vipstore-aura.vercel.app) ·
[Join Discord Aura](https://discord.gg/aura)

</div>

---

## Ringkasan

**Maul FiveM Boost** adalah suite optimasi sistem Windows dan manajemen FiveM berbasis **Electron + React + TypeScript**, dilengkapi **Web Storefront Next.js** untuk pratinjau aplikasi *read-only*, pembelian **VIP Key**, pemesanan **Jasa Inul & Tweaks**, verifikasi **Testimoni**, serta **Portal Admin/Reseller** yang terintegrasi dengan **Supabase** dan **Discord**.

Setiap perubahan registry/service di aplikasi desktop dilengkapi **backup otomatis sebelum eksekusi** sehingga aman dikembalikan (**Revert**) ke kondisi awal kapan saja.

---

## Fitur Utama Aplikasi Desktop (`v1.6.1`)

### 1. Home Telemetry & Tour Guide Interaktif Free Tier
- **Live Hardware Telemetry**: Pantau penggunaan & suhu CPU, GPU/VRAM, RAM real-time dengan grafik sparkline, uptime, serta detail periferal (Mouse DPI/polling Hz/baterai, Keyboard, dan Monitor/Refresh Rate).
- **Tour Guide Spotlight Free Tier**: Otomatis memandu pengguna baru Free Tier lewat 4 langkah singkat saat pertama kali masuk Home, lengkap dengan tombol **`Panduan`** di header Home untuk diputar ulang kapan saja.

### 2. Tombol `Game Mode` ON/OFF Terpusat (Atas Tengah)
- Satu tombol **`Game Mode`** di atas tengah *title bar* yang menyalakan atau mematikan seluruh mesin **Game Mode FPS++** dan **PulseRAM** sekaligus:
  - **Game Mode FPS++**: Power Plan Ultra/High Performance, Anti-Downclock (Clock Guard), Hold Timer Resolution `0.5ms`, MMCSS Games Priority tinggi, Foreground Boost + Background Throttling watchdog, serta opsi Auto-Close junk apps.
  - **PulseRAM Smart Guard**: Tuning memori gaming (`LargeSystemCache`, `DisablePagingExecutive`), menonaktifkan SysMain secara aman tanpa mematikan Prefetch, serta pembersihan berkala *Working Set* & *Standby RAM*.
  - Mengunci opsi *Minimize to Tray* selama daemon aktif dan memulihkan seluruh pengaturan Windows saat dimatikan.

### 3. Strafe, Network, Internet Test & Optimize PC
- **Strafe FiveM**: Penyetelan respons keyboard/input (*Zero Delay*, repeat rate, FilterKeys/StickyKeys).
- **Network Tweaks**: Tuning TCP/UDP, LLMNR, NetBIOS, Energy-Efficient Ethernet, Interrupt Moderation, Offload, dan RX/TX Buffers.
- **Internet Test**: Pengukuran ping, jitter, packet loss, download/upload, dan *Bufferbloat* langsung dari aplikasi.
- **Optimize PC**: Paket optimasi privasi, explorer, konteks menu, dan responsivitas Windows + Custom Preset Export/Import.

### 4. PLUS Suite (17 Modul) & Encrypted Presets (`MAULP1`)
- **10 Modul Tuning Spesifik**: `GPU`, `CPU`, `FPS`, `Latency`, `Network`, `Services`, `Memory`, `Disk`, `System`, dan `Win Opti`.
- **Encrypted Presets (`MAULP1`)**:
  - **Maul Free Boost** (terbuka gratis untuk semua user) dan **Maul VIP Extreme** / import `.maulpreset` (**VIP Low Latency** dsb.) dengan validasi **Password Operator 1x pakai** dari Web Admin.
  - **Auto-Revert Otomatis Saat Ganti Preset**: Berpindah antar preset (`Free ↔ VIP Extreme ↔ VIP Low Latency`) otomatis melepas tweak preset aktif sebelumnya terlebih dahulu secara berurutan terbalik sebelum menerapkan preset baru.
  - **Mesin Apply/Revert Cepat**: Menggunakan query `reg.exe` native, cache pengecekan Administrator, backup langsung dari hasil scan awal, dan batching per modul.
  - **Perlindungan Pemakaian Harian**: Menjaga **Windows Search**, **NVIDIA Control Panel Scaling**, **180Hz Fullscreen Exclusive Alt+Tab**, Bluetooth Audio, Printer, Webcam, Notifikasi, Clipboard (`Win+V`), BITS, Controller Xbox, software periferal (Logitech, Razer, SteelSeries, Corsair), serta overlay clipping (NVIDIA, Medal, Discord) tetap normal.
- **Aksi Tambahan**: `Performance Boost`, `RAM Flush`, `Process Flush` (dengan whitelist sistem & anti-cheat seperti Vanguard/EAC/BattlEye/FiveM), `Remove Bloat`, dan `Service Toggle`.

### 5. FiveM Manager
- Manajemen lengkap folder FiveM: **Citizen Packs**, **Mods**, **Addons**, **ReShade Presets**, **BloodFX Lock**, **Kill Effects**, serta **Per-City Cache Profile Switcher** dan **Server List** (menjaga agar FiveM terdeteksi tertutup sebelum modifikasi folder).

### 6. Fitur VIP Khusus
- **AI Tweak Advisor**: Analisis hardware mendalam + saran BIOS & rekomendasi tweak ON/OFF.
- **GPU Optimizer (NVIDIA & AMD)**: Core/Memory offset, Power/Temp limit, dan Fan Curve.
- **Kizzy Auto-Tuner**: Stack optimasi 1-klik + Restore.
- **VIP Browser & App Debloater** + **Smart Debloater**.

### 7. Keamanan, Troubleshoot & Auto-Update
- **System Restore Point Awal (Opsional)**: Menjelaskan fungsi backup Windows saat pertama kali masuk dengan opsi **Buat Sekarang** atau **Nanti Saja (Lewati)** (ramah untuk Windows Custom/Lite).
- **Troubleshoot & Fix**: Alat perbaikan 1-klik (Bluetooth, NVIDIA, Windows Installer, Audio Kresek, SFC/DISM, Winsock/TCP/DNS, WiFi, Timer, Performance Counters, dan Reset All Tweaks).
- **Auto-Updater Terverifikasi**: Cek update otomatis ke Supabase/GitHub dengan verifikasi hash **SHA-256** sebelum instalasi.

---

## Perbandingan Free Tier vs VIP

| Fitur / Modul | Free Tier | VIP Member |
| :--- | :---: | :---: |
| Home Telemetry, Game Mode + PulseRAM (`Title Bar`), Internet Test | Terbuka | Terbuka |
| Tour Guide Interaktif Free Tier | Terbuka | Opsional via tombol Panduan |
| Strafe FiveM, Network, Optimize PC | 18 Tweak Inti | Seluruh Tweak Penuh |
| FiveM Manager (Citizen, Mods, ReShade, BloodFX, Cache Profiles) | Terbuka | Terbuka |
| PLUS Presets (`Maul Free Boost`) | Terbuka | Free + VIP Presets |
| Modul PLUS Tuning (GPU, CPU, FPS, Network, Services, Memory, Disk, System, Win Opti) | Kategori Dasar Aman | Seluruh Kategori Lengkap |
| PLUS Latency, Performance Boost, Remove Bloat, Service Toggle | Terkunci | Terbuka Penuh |
| Tab VIP (AI Advisor, GPU Optimizer, Kizzy Auto-Tuner, Smart/Browser Debloater) | Terkunci | Terbuka Penuh |

---

## Web Storefront & Portal Admin (`web/`)

Website Next.js pendamping aplikasi desktop mencakup:
- **Interactive App Preview (`/preview`)**: Simulasi tampilan aplikasi desktop versi *read-only* langsung di browser.
- **VIP Store & Pembayaran QRIS (`/#paket`, `/order`)**: Pembelian VIP Key (1 Bulan, 3 Bulan, Lifetime), dukungan kode referral, pengecekan keanggotaan Discord Aura otomatis, dan pelacakan status pesanan.
- **Jasa Inul & Tweaks (`/order-tweaks`)**: Paket *Tweaks Only (80K)*, *Inul + Tweaks USB (150K)*, dan *Inul + Tweaks Tanpa USB (200K)* lengkap dengan pembuatan tiket teks & voice Discord otomatis.
- **Testimoni Pembeli (`/#testimoni`)**: Input gambar langsung menggunakan **`Ctrl+V`** (otomatis dikompresi ke WebP/JPEG), rating bintang 1–5, filter kategori pesanan, verifikasi member Discord Aura + status *Verified Buyer*, moderasi Admin sebelum tampil, dan tampilan *marquee* beranimasi di halaman utama.
- **Portal Admin & Reseller (`/dashboard`, `/login`)**: Manajemen transaksi VIP Key, Order Jasa Tweaks, Generate Password Preset 1x Pakai, Monitoring Pengguna App (blokir HWID), Moderasi Testimoni, dan Pengaturan Paket.

---


## Instalasi untuk Pengguna

1. Unduh installer **`Maul.FiveM.Boost.Setup.v1.6.1.exe`** dari halaman [GitHub Releases](https://github.com/Notkizzyy/maul-fivem-boost-releasesv/releases).
2. Jalankan installer dan selesaikan pemasangan di Windows 10 / Windows 11 (64-bit).
3. Buka **Maul FiveM Boost** sebagai **Administrator** agar seluruh optimasi registry, service, Power Plan, dan PulseRAM berjalan penuh.
4. Login dengan akun **Discord** yang sudah bergabung di server Discord Aura.

---


## Keamanan & Catatan Penggunaan

- Aplikasi menggunakan mekanisme **Backup Before Modify** untuk setiap tweak registry/service serta dukungan **Windows System Restore Point**.
- **Process Flush** dan **RAM Flush** melindungi proses kritis Windows, driver GPU, Windows Search, Display Policy, software periferal gaming, aplikasi clipping, dan *anti-cheat* (Vanguard, EAC, BattlEye, FiveM).
- Beberapa tweak ekstrem pada paket **VIP Extreme** menonaktifkan fitur mitigasi/keamanan Windows demi *frame pacing* dan latensi serendah mungkin—gunakan sesuai kebutuhan dan pastikan memahami efek sebelum mengaktifkan.

---

<div align="center">

**Develop by Kizzy / Maul Studio** · **Aura Mods X Maul FiveM Booster**

</div>
