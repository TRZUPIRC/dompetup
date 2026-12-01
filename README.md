<div align="center">

<img src="assets/banner.svg" alt="DompetUp — Finance tracker, offline and private" width="100%"/>

<br/>

![Version](https://img.shields.io/badge/version-1.0.0-7C3AED?style=for-the-badge&labelColor=0B0720)
![Platform](https://img.shields.io/badge/Android-7.0%2B-4ADE80?style=for-the-badge&logo=android&logoColor=4ADE80&labelColor=0B0720)
![Offline](https://img.shields.io/badge/100%25-Offline-A78BFA?style=for-the-badge&labelColor=0B0720)
![License](https://img.shields.io/badge/license-MIT-22C55E?style=for-the-badge&labelColor=0B0720)

![Kotlin](https://img.shields.io/badge/Kotlin-2.3-7F52FF?style=flat-square&logo=kotlin&logoColor=white&labelColor=0B0720)
![Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white&labelColor=0B0720)
![Room](https://img.shields.io/badge/Room-SQLite-22C55E?style=flat-square&labelColor=0B0720)
![Hilt](https://img.shields.io/badge/DI-Hilt-A78BFA?style=flat-square&labelColor=0B0720)

**[⬇️ Download APK](../../releases/latest)** &nbsp;•&nbsp; **[🐞 Report a bug](../../issues)** &nbsp;•&nbsp; **[🇮🇩 Bahasa Indonesia](#-bahasa-indonesia)**

</div>

---

## ⚡ What is DompetUp?

**DompetUp** is a simple, private, and fully **offline** finance tracker for Android. Record income and expenses, watch your balance update in real time, and keep personal and business money in separate wallets — **no account, no internet, no tracking.** Everything lives on your device.

> 🛰️ *Your money, your device, your rules.*

## 🧬 Features

| | Feature | Description |
|---|---|---|
| 💰 | **Transactions** | Record income & expenses; balance is calculated automatically in real time |
| 👛 | **Multi-wallet** | Create multiple DompetUp wallets (personal / business) — swipe to switch, rename, or delete |
| 📅 | **Monthly view** | Filter everything by month to see your summary per period |
| 📊 | **Breakdown & charts** | Domain / subdomain breakdown for income and expenses, plus a line chart of the daily balance trend |
| 📈 | **Statistics** | Transaction stats and a list grouped by date |
| 📄 | **PDF reports** | Export monthly & yearly financial reports |
| 🔁 | **JSON export / import** | Move to a new phone or keep a manual backup |
| 💱 | **Currency** | Pick your currency (defaults to your device's country) |
| 🌐 | **Bilingual** | Indonesian & English |
| 🔐 | **Biometric lock** | Protect the app with your phone's built-in fingerprint / face unlock |
| 🔒 | **Private by design** | All data stays local — no sign-up, no cloud |

## 🚀 Install

1. Open the **[Releases](../../releases/latest)** page and download `dompetup-v100.apk`
2. Allow *install from unknown sources* if Android asks
3. Open the APK and follow the prompts

**Requirements:** Android 7.0 (API 24) or newer.

## 🛠️ Tech Stack

```text
Language      Kotlin
UI            Jetpack Compose + Material 3 + Navigation
Architecture  MVVM + Repository pattern
Database      Room (SQLite) + Flow + Coroutines
DI            Hilt
Preferences   DataStore
Security      AndroidX Biometric
Storage       Local only (offline-first)
```

## 🏗️ Build from source

```bash
git clone <this-repo-url>
cd dompetup

# optional: signing config for release builds
cp keystore.properties.example keystore.properties
cp local.properties.example local.properties

./gradlew assembleDebug      # debug APK
./gradlew assembleRelease    # release APK (needs signing config)
```

Open the project in **Android Studio** (latest stable) with **JDK 17+**.

## 🤝 Contributing

Bug reports and ideas are welcome — open an **[Issue](../../issues)**. This is the first release, so your feedback really helps. 🙏

## 📜 License

Released under the **MIT License** — see [LICENSE](LICENSE).

<div align="center">

Made with 💜 by **UPIRC**

</div>

---

<a id="-bahasa-indonesia"></a>

<div align="center">

# 🇮🇩 Bahasa Indonesia

<img src="assets/logo.png" alt="Logo DompetUp" width="120"/>

</div>

## ⚡ Apa itu DompetUp?

**DompetUp** adalah aplikasi pencatat keuangan Android yang simpel, privat, dan sepenuhnya **offline**. Catat pemasukan dan pengeluaran, pantau saldo secara real-time, dan pisahkan uang pribadi dan bisnis dalam dompet berbeda — **tanpa akun, tanpa internet, tanpa pelacakan.** Semua data tersimpan di perangkat Anda.

> 🛰️ *Uangmu, perangkatmu, aturanmu.*

## 🧬 Fitur

| | Fitur | Keterangan |
|---|---|---|
| 💰 | **Transaksi** | Catat pemasukan & pengeluaran, saldo terhitung otomatis secara real-time |
| 👛 | **Multi-dompet** | Buat beberapa DompetUp (pribadi / bisnis) — geser untuk berpindah, ubah nama, atau hapus |
| 📅 | **Tampilan bulanan** | Filter data per bulan untuk melihat ringkasan sesuai periode |
| 📊 | **Rincian & grafik** | Rincian domain / subdomain pemasukan dan pengeluaran, plus grafik garis tren saldo harian |
| 📈 | **Statistik** | Statistik transaksi dan daftar yang dikelompokkan per tanggal |
| 📄 | **Laporan PDF** | Ekspor laporan keuangan bulanan & tahunan |
| 🔁 | **Ekspor / Impor JSON** | Pindah ke HP baru atau cadangan manual |
| 💱 | **Mata uang** | Pilih mata uang (otomatis mengikuti negara perangkat) |
| 🌐 | **Dua bahasa** | Indonesia & English |
| 🔐 | **Kunci biometrik** | Amankan aplikasi dengan sidik jari / wajah bawaan HP |
| 🔒 | **Privat sejak desain** | Data tetap lokal — tanpa pendaftaran, tanpa cloud |

## 🚀 Instalasi

1. Buka halaman **[Releases](../../releases/latest)** dan unduh `dompetup-v100.apk`
2. Izinkan *instal dari sumber tidak dikenal* jika diminta Android
3. Buka berkas APK dan ikuti petunjuk instalasi

**Kebutuhan:** Android 7.0 (API 24) atau lebih baru.

## 🛠️ Teknologi

Kotlin • Jetpack Compose + Material 3 • MVVM + Repository • Room + Flow + Coroutines • Hilt • DataStore • AndroidX Biometric • penyimpanan lokal (offline-first).

## 🤝 Kontribusi

Laporan bug dan ide sangat diterima lewat **[Issues](../../issues)**. Ini rilis perdana, jadi masukan Anda sangat membantu. 🙏

## 📜 Lisensi

Dirilis dengan **Lisensi MIT** — lihat [LICENSE](LICENSE).

<div align="center">

Dibuat dengan 💜 oleh **UPIRC**

</div>
