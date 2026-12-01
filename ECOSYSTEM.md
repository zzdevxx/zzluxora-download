# ECOSYSTEM.md | zzluxora-download

Portal unduhan publik ZZLUXORA. Juga memuat simulator browser yang menerjemahkan mood audio ke DMX512.

Dokumen ini adalah kontrak lintas repo. Setiap angka dan hash di sini diambil dari berkas aktual pada 2 Desember 2026.

---

## 1. Posisi dalam ekosistem

| Repo | Peran | Lokal | Remote |
|:---|:---|:---|:---|
| zzluxora | Konsol panggung (sumber rilis) | `D:\ANDREAS\PERSONAL\zzluxora` | [github](https://github.com/zzdevxx/zzluxora) |
| **zzluxora-download** | Portal unduhan dan simulator | `D:\ANDREAS\PERSONAL\zzluxora-download` | [github](https://github.com/zzdevxx/zzluxora-download) |
| esp32-artnet-dmx | Modul hardware yang dirujuk | `D:\ANDREAS\PERSONAL\esp32-artnet-dmx` | [github](https://github.com/zzdevxx/esp32-artnet-dmx) |
| zz-fixture | Katalog profil lampu | `D:\ANDREAS\PERSONAL\zz-fixture` | [github](https://github.com/zzdevxx/zz-fixture) |
| zzluxora-thesis | Naskah skripsi (privat) | `D:\ANDREAS\PERSONAL\zzluxora-thesis` | privat |

Portal live: [https://zzdree.my.id/zzluxora/](https://zzdree.my.id/zzluxora/)
Origin Pages: [https://zzdevxx.github.io/zzluxora-download/](https://zzdevxx.github.io/zzluxora-download/)

Peta ekosistem lengkap: [../zzluxora/ECOSYSTEM.md](../zzluxora/ECOSYSTEM.md)

---

## 2. Berkas yang menjadi kontrak

| Berkas | Peran |
|:---|:---|
| `release_manifest.json` | Dideklarasikan identik dengan milik repo `zzluxora` |
| `release.js` | Pengisi halaman dan tautan unduhan |
| `app.js` | Logika simulator dan antarmuka |
| `index.html` | Halaman portal dan simulator |
| `style.css` | Sistem visual |
| `tests/` | Pengujian portal |
| `PRD.md`, `DESIGN.md`, `DOCUMENTATION.md` | Dokumen produk dan desain |

### Isi manifest

| Field | Nilai |
|:---|:---|
| `app` | `ZZLUXORA` |
| `tag` | `v10.1` |
| `version` | `10.1.0` |
| `released_at` | `2026-11-25T23:01:01Z` |
| `installer_name` | `ZZLUXORA-Setup-10.1.0.exe` |
| `installer_size_bytes` | `80544241` |
| `installer_size_mb` | `76.8` |
| `installer_sha256` | `03fdef2953395d1713a3b0c45b6d186b91342693981565dce67ad474611f3508` |

### Blok `ecosystem` di manifest

Manifest memuat tautan lintas repo. Ini membuat hubungan antar repo hidup di mesin, bukan hanya di dokumen:

| Kunci | URL |
|:---|:---|
| `console` | `https://github.com/zzdevxx/zzluxora` |
| `firmware` | `https://gitlab.com/zzdevxx/esp32-artnet-dmx` |
| `fixtures` | `https://github.com/zzdevxx/zz-fixture` |
| `thesis` | `https://gitlab.com/zzdevxx/zzluxora-thesis` |
| `portal` | `https://zzdree.my.id/zzluxora/` |

Catatan penting: dua entri di blok itu menunjuk ke GitLab, dan `thesis` menunjuk ke repo privat. Jangan menampilkan entri `thesis` di halaman publik. Sebelum mempercayai entri GitLab, verifikasi URL sebenarnya lewat `git remote -v` di repo terkait.

---

## 3. Aturan sinkronisasi

1. `release_manifest.json` harus identik byte per byte dengan milik `zzluxora`. Ubah keduanya bersamaan.
2. Portal tidak menentukan versi. Versi berasal dari `zzluxora/core/version.py` dan rilis yang diterbitkan.
3. Jangan menautkan repo privat `zzluxora-thesis` dari halaman publik.
4. Jalankan pengujian portal setelah mengubah manifest atau `release.js`.
5. Simulator di portal harus tetap konsisten dengan model warna konsol:

| Konsep | Sumber di konsol |
|:---|:---|
| Pemetaan valence-arousal ke HSV | `zzluxora/core/color_engine.py` |
| Dekomposisi RGBW `W = min(R,G,B)` | `zzluxora/core/color_engine.py` |
| Universe dan port Art-Net | `zzluxora/core/artnet_sender.py`, port 6454 |
| Profil kanal fixture | `zzluxora/fixtures/*.zfx` |

---

## 4. Status verifikasi terakhir

| Pemeriksaan | Hasil |
|:---|:---|
| `release_manifest.json` vs `zzluxora/release_manifest.json` | identik |
| Tag manifest | `v10.1`, cocok dengan `zzluxora/core/version.py` |
| Blok `ecosystem` | lima kunci terisi |
| Branch | `main`, belum ada upstream terkonfigurasi |
| Remote | `origin`, `codeberg`, `github` |
| Commit terakhir | `c3d1799` 1 Des 2026 |

---

## 5. Bagian lain ekosistem

| Ekosistem | Repo | Dokumen |
|:---|:---|:---|
| Banklycs | banklycs, banklycs-download | [../banklycs/ECOSYSTEM.md](../banklycs/ECOSYSTEM.md) |
| Kinglight | kinglight, kinglight-download | [../kinglight/ECOSYSTEM.md](../kinglight/ECOSYSTEM.md) |
| ZZLUXORA (skripsi) | esp32-artnet-dmx, zz-fixture, zzluxora, zzluxora-download, zzluxora-thesis | [../zzluxora/ECOSYSTEM.md](../zzluxora/ECOSYSTEM.md) |
