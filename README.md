<p align="center">
  <img src="assets/branding/1a1ec01f6458adecccb605200d42f47c.png" alt="Community Emblem" width="100" align="middle">&nbsp;
  <img src="assets/branding/de1937c1ec3116f80e7913e779046415.png" alt="GFL2 Exilium Bahasa Indonesia Global" width="360" align="middle">&nbsp;
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/branding/flag-indonesia-static.png">
    <img src="assets/branding/flag-indonesia-animated.gif" alt="Bendera Merah Putih berkibar" width="76" align="middle">
  </picture>
</p>

# GFL2 Exilium Bahasa Indonesia — Global

Paket teks Bahasa Indonesia buatan komunitas untuk **Girls’ Frontline 2: Exilium Global** di PC Windows. Paket ini menggunakan slot **Thai/Thailand**.

**Proyek lokalisasi komunitas tidak resmi.** Hak atas aset game tetap dimiliki oleh masing-masing pemegang hak.

[Unduh](#unduh) · [Cara pasang](#cara-pasang) · [Pulihkan](#pulihkan-file-asli) · [Pembaruan](#pembaruan) · [Dukungan](#dukungan)

[![Discord Raizei Links](https://img.shields.io/badge/Discord-Raizei%20Links-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/v3fWj2baf)
[![YouTube Raizei](https://img.shields.io/badge/YouTube-Raizei-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/c/Raizei)

## Unduh

> [!WARNING]
> Paket ini memodifikasi file game. Penggunaan mod dapat berisiko terkena ban. Cadangkan file asli dari versi game yang sama sebelum memasang.

[**Unduh 2.1 Unbound Peacebringer - Cecilia - LangPackageTableThthData.bytes**](https://github.com/RaizeiID/GFL2-Bahasa-Indonesia-Global/releases/download/v2.1/LangPackageTableThthData.bytes)

| Kompatibilitas | Baseline paket |
| --- | --- |
| Client | Global · PC Windows |
| Bahasa di pengaturan game | Thai/Thailand |
| Katalog klien | `31046` |
| Build Steam | `26075816` |
| Snapshot | 31 Desember 2026 |

Paket mencakup file teks utama. Label pilihan bahasa dan sebagian teks sistem dapat tetap memakai bahasa bawaan. Terjemahan mengikuti cakupan mod pada snapshot di atas.

### Verifikasi SHA-256

Jalankan perintah ini di PowerShell dari folder unduhan, lalu cocokkan hasilnya dengan checksum paket Indonesia.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath 'LangPackageTableThthData.bytes'
```

```text
LangPackageTableThthData.bytes (paket Indonesia)
E5D36229BAD8F3AC1B293B0673936E55811108BAE9D90085111DCC9E4AC0F055

LangPackageTableEnusData.bytes (baseline English Global)
807D601377AA40C0AF05029C5FC80E7CA37E13EEFF0A9C2E855307D9BA93F228
```

## Cara pasang

1. Pilih **Thai/Thailand** di pengaturan game. Jika game meminta unduhan bahasa, tunggu sampai selesai, lalu tutup game dan launcher.
2. Dari folder instalasi game Global, buka folder berikut.

   ```text
   GF2_Exilium_Data\LocalCache\Data\Table
   ```

3. Salin `LangPackageTableThthData.bytes` yang asli ke folder cadangan di luar folder game.
4. Cocokkan katalog klien, build, dan checksum unduhan dengan bagian [Unduh](#unduh). Salin paket Indonesia ke folder `Table`, pilih **Timpa/Replace**, dan pertahankan nama `LangPackageTableThthData.bytes`.
5. Buka game dengan **Thai/Thailand** tetap dipilih.

## Pulihkan file asli

Tutup game dan launcher. Salin kembali cadangan `LangPackageTableThthData.bytes` dari versi game yang sama ke folder `Table`, lalu timpa file mod.

Update game dapat mengganti file mod. Periksa kompatibilitas dan checksum paket sebelum memasang ulang.

## Pembaruan

### 2.1 **Unbound Peacebringer** - Cecilia

31 Desember 2026 · Pembaruan terjemahan konten Cecilia untuk katalog Global `31046`.

[Catatan rilis dan unduhan](https://github.com/RaizeiID/GFL2-Bahasa-Indonesia-Global/releases/tag/v2.1)

### Update Bahasa 2.0 - 30 Desember 2026

Revisi besar terjemahan cerita utama Chapter 1–19, Chiral Redundancy Part 2, prolog, tutorial, 24 bagian event, dan antarmuka. Paket ini memuat 174.708 entri yang berubah dibandingkan dengan paket Shadowless 23 Desember 2026.

[Catatan rilis dan unduhan](https://github.com/RaizeiID/GFL2-Bahasa-Indonesia-Global/releases/tag/v2.0)

### 22 Desember 2026

Pembaruan kumulatif ini merevisi deskripsi dan mekanik **Koleda** dan **Asteria**, serta mengoreksi nama dalam Iliad, termasuk **Team Limonad** dan **Zucchero Squad**.

## Dukungan

[Laporkan masalah di GitHub Issues](https://github.com/RaizeiID/GFL2-Bahasa-Indonesia-Global/issues). Sertakan versi klien, build Steam, bahasa yang dipilih, lokasi teks di dalam game, dan tangkapan layar yang sudah menyembunyikan data akun atau informasi pribadi.

[Discord Raizei Links](https://discord.gg/v3fWj2baf) · [YouTube Raizei](https://www.youtube.com/c/Raizei)

## Kredit

[RaizeiID](https://github.com/RaizeiID) mengelola repositori paket komunitas ini. Nama game merujuk pada **Girls’ Frontline 2: Exilium**.

Animasi bendera karya [BlenderTimer](https://blendertimer.com/flags-of-the-world) ([lisensi BT-M](https://blendertimer.com/licenses/bt-m)) · [Bendera versi statis](assets/branding/flag-indonesia-static.png).
