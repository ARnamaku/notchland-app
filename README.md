<p align="center">
  <img src="docs/icon.png" width="112" alt="Logo Notchland">
</p>

<h1 align="center">Notchland</h1>

<p align="center">
  <b>Bahasa Indonesia</b> · <a href="README.en.md">English</a>
</p>

<p align="center">
  <b>Dynamic Island untuk Windows dan Linux.</b><br>
  Island kecil di tepi atas layar: diam saat tidak dipakai, memberi kabar saat perlu,<br>
  dan membuka panel lengkap saat kursor diarahkan ke sana.
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ Unduh versi terbaru</b></a> ·
  <a href="#cara-memasang">Cara memasang</a> ·
  <a href="#fitur">Fitur</a> ·
  <a href="docs/PANDUAN.md">Panduan</a> ·
  <a href="https://saweria.co/notchland"><b>☕ Dukung di Saweria</b></a>
</p>

<p align="center">
  <img src="docs/preview.png" alt="Pratinjau Notchland: panel musik terbuka di tepi atas layar">
</p>

---

## Pratinjau

| Saat diam | Notifikasi ibadah |
|---|---|
| ![Mata Notchland saat diam](docs/preview-mata.png) | ![Notifikasi waktu sholat dengan tombol Tutup](docs/preview-adzan.png) |

| Musik & lirik | Jadwal sholat |
|---|---|
| ![Tab Musik](docs/preview-musik.png) | ![Tab Ibadah](docs/preview-prayer.png) |

| Hari ini | Panel kontrol |
|---|---|
| ![Tab Hari ini: kalender, agenda, tugas, cuaca](docs/preview-today.png) | ![Tab Kontrol: Wi-Fi, Bluetooth, volume, kecerahan](docs/preview-control.png) |

| Pengaturan (gelap) | Pengaturan (terang) |
|---|---|
| ![Pengaturan mode gelap](docs/preview-pengaturan-gelap.png) | ![Pengaturan mode terang](docs/preview-pengaturan-terang.png) |

---

## Cara memasang

### Windows 10 / 11

1. Buka halaman [**Releases**](../../releases/latest) dan unduh **`Notchland_x.y.z_x64-setup.exe`**.
2. Jalankan file tersebut.
   - Bila muncul **Open File – Security Warning**, klik **Run**.
   - Bila muncul **Windows protected your PC** (SmartScreen), klik **More info → Run anyway**.

   Peringatan ini muncul karena penginstal belum memakai sertifikat tanda tangan digital berbayar, bukan karena berbahaya.
3. Ikuti langkah penginstal: **Next → Install → Finish**. Centang *Create desktop shortcut* bila ingin pintasan di desktop.
4. Island langsung muncul di tepi atas layar. Arahkan kursor ke island untuk membuka panel.

> **Tips lokasi:** supaya jadwal sholat dan cuaca tepat, nyalakan **Settings → Privacy & security → Location → Location services** dan **Let desktop apps access your location**. Bila lokasi otomatis meleset, buka Pengaturan Notchland → **Ibadah → Cari kota atau kabupaten**.

### Memperbarui ke versi baru

Tidak perlu uninstall. Pilih salah satu:

- **Dari dalam aplikasi:** Pengaturan → **Tentang → Periksa pembaruan → Perbarui sekarang**. Notchland mengunduh versi baru, memasangnya, lalu terbuka lagi.
- **Manual:** unduh penginstal versi baru dari [Releases](../../releases/latest), lalu jalankan. Versi lama langsung diperbarui, dan pengaturan serta data tetap aman.

### Linux

Unduh dari [Releases](../../releases/latest) sesuai distro:

| Distro | Berkas | Cara pasang |
|---|---|---|
| Semua distro | `Notchland_x.y.z_amd64.AppImage` | `chmod +x Notchland_*.AppImage && ./Notchland_*.AppImage` |
| Ubuntu, Debian, Linux Mint | `Notchland_x.y.z_amd64.deb` | `sudo apt install ./Notchland_*_amd64.deb` |
| Fedora, openSUSE | `Notchland-x.y.z-1.x86_64.rpm` | `sudo dnf install ./Notchland-*.rpm` |
| CachyOS, Arch, Manjaro | `AppImage`, atau paket `.deb` lewat `debtap` | Paling mudah memakai AppImage |

Di COSMIC, KDE Plasma, Hyprland, Sway, dan niri, island tampil di lapisan paling atas lewat *layer-shell*. Di GNOME, island berjalan lewat XWayland.

> Panduan pemakaian lengkap (lokasi, dua monitor, menyingkir, hemat baterai, FAQ) ada di [**docs/PANDUAN.md**](docs/PANDUAN.md).

### Membuka pengaturan

Notchland hanya satu aplikasi. Untuk membuka **Pengaturan**, pilih salah satu:

- Klik **Notchland** lagi di menu Start atau desktop saat island sudah berjalan.
- Klik ikon Notchland di tray, lalu pilih **Pengaturan**.
- Buka tab **Atur** di island, lalu klik **Buka Pengaturan Notchland**.

### Menghapus

- **Windows:** Settings → Apps → **Notchland** → Uninstall.
- **Linux:** hapus berkas AppImage, atau `sudo apt remove notchland` / `sudo dnf remove notchland`.

---

## Fitur

| Bagian | Isi |
|---|---|
| **Mata** | Mata yang mengikuti kursor, berkedip, dan berganti ekspresi (senyum, sedih, marah, mengantuk, melirik) dengan animasi halus. Ada belasan model mata, warna, dan aksesori. Mata ikut bereaksi pada baterai, CPU, dan musik. |
| **Musik** | Judul, artis, sampul, progres, dan tombol putar dari Spotify, YouTube, atau pemutar lain. **Lirik berjalan** otomatis. Scroll di island untuk mengatur volume. |
| **Ibadah** | Jadwal sholat offline kriteria Kemenag, hitung mundur, adzan (nada bawaan atau file sendiri), imsak dan buka puasa saat Ramadan, serta jadwal ibadah lain. Notifikasi waktu sholat bisa ditutup dengan tombol **Tutup**. |
| **Hari ini** | Kalender dengan hari libur nasional, tanggal Hijriah, agenda (termasuk iCal, dengan tombol Gabung untuk Meet/Zoom/Teams), daftar tugas, cuaca, dan penghitung minum. |
| **Timer** | Timer, Pomodoro, dan stopwatch. |
| **Alat** | Shelf file, riwayat clipboard, **kirim file ke HP** lewat QR dan Wi-Fi, tangkap layar, dan rekam layar. |
| **Kontrol** | Wi-Fi, Bluetooth, mode gelap, senyap, lampu malam, hemat daya, ambil warna, kunci layar, daya, serta slider volume dan kecerahan. |
| **Sistem** | CPU, RAM, baterai, dan semua disk dengan kecepatan baca/tulis. |
| **Notifikasi** | Notifikasi sistem tampil ringkas di island, dengan **mode rapat** saat mic dipakai. Kode OTP bisa disalin sekali klik. |
| **AI coding** | Persetujuan perintah dari **Claude Code** dan **Gemini CLI** langsung dari island. |
| **Dock** *(Windows)* | Bar aplikasi di bawah layar dengan ikon asli, bisa menggantikan taskbar. |
| **Wallpaper** | Wallpaper abstrak yang serasi dengan tema island, atau dari folder sendiri. |
| **Perilaku** | Island **menyingkir** jadi pil jam saat ada jendela di bawahnya, daftar aplikasi pengecualian, tab yang bisa diatur, dan sembunyi otomatis saat layar penuh. |
| **Tampilan** | 16 tema gradasi, efek, ukuran manual, mode notch atau melayang, serta posisi kiri/tengah/kanan. |
| **Umum** | Jalan saat komputer menyala, pilihan monitor (utama, ikuti kursor, atau monitor tertentu), mode hemat GPU, cadangan pengaturan, dan **Pengaturan mode terang/gelap**. |

---

## Dukung Notchland

Notchland gratis. Kalau aplikasi ini membantu, kamu bisa mendukung pengembangannya lewat Saweria:

<p align="center">
  <a href="https://saweria.co/notchland"><b>☕ saweria.co/notchland</b></a>
</p>

Terima kasih! Setiap dukungan membantu menambah fitur baru dan memperbaiki bug lebih cepat.

---

## Untuk pengembang: API progres

Notchland mendengarkan di `http://127.0.0.1:47613`, hanya dari komputer itu sendiri. Lewat API ini, skrip atau website buatan sendiri bisa menampilkan progres di island:

```bash
curl -X POST http://127.0.0.1:47613/progress \
  -H "Content-Type: application/json" \
  -d '{"id":"video-1","title":"Render video","app":"Generator AI","percent":42}'

# selesai (atau "status":"error" bila gagal)
curl -X POST http://127.0.0.1:47613/progress -d '{"id":"video-1","title":"Render video","status":"done"}'
```

```js
fetch('http://127.0.0.1:47613/progress', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ id: jobId, title: 'Generate video', percent }),
}).catch(() => {}); // abaikan bila Notchland tidak berjalan
```

Progres yang tidak diperbarui selama 2 menit dianggap berhenti. `GET /ping` mengembalikan versi Notchland.

---

## Bantuan & lisensi

- Laporkan masalah atau usulan fitur di halaman [**Issues**](../../issues), atau lewat Pengaturan → Tentang → **Laporkan**.
- Dibuat oleh [**Celebytes**](https://celebytes.com) · GitHub [notchland-app](https://github.com/ARnamaku/notchland-app).
- Panduan lengkap: [docs/PANDUAN.md](docs/PANDUAN.md).
- Lisensi: **freeware**. Gratis dipakai dan dibagikan, tetapi tidak boleh dijual atau dimodifikasi. Lihat [LICENSE](LICENSE).
