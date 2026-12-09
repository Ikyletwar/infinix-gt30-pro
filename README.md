# Infinix GT 30 Pro — Landing Page

Halaman penggemar (fan-made) untuk **Infinix GT 30 Pro**: satu file HTML statis tanpa build step, tanpa dependensi JS/CSS eksternal selain Google Fonts.

> Bukan situs resmi Infinix. Spesifikasi & harga mengacu pada data resmi dan GSMArena.

## Isi

- **Hero** — tagline "Outplay The Rest", harga resmi & harga promo flash sale
- **Performa** — AnTuTu, suhu, efisiensi baterai (bar chart animasi)
- **Varian** — 12/512 GB (Rp 4.699.000) dan 8/256 GB (Rp 3.999.000) + kalkulator total
- **Desain** — bodi 8 mm, 189 g, GT Triggers, IP64
- **Spesifikasi lengkap** — layar, chipset, kamera, baterai, konektivitas
- **Animasi** — scroll reveal (IntersectionObserver), progress bar, cursor glow, grain overlay

## Spesifikasi singkat

| Komponen | Detail |
|---|---|
| Layar | 6,78" AMOLED 144Hz, 1224 × 2720, 4.500 nits peak |
| Chipset | MediaTek Dimensity 8350 Ultimate (4nm) |
| Kamera | 108MP f/1.9 OIS + 8MP ultrawide 111° |
| Baterai | 5.500mAh, 45W kabel / 30W wireless |
| Audio | JBL stereo, GT Triggers |
| Proteksi | IP64 |

## Menjalankan lokal

```bash
python3 -m http.server 8080
# buka http://localhost:8080
```

Atau langsung buka `index.html` di browser.

## Deploy

Di-host otomatis dengan **GitHub Pages** dari branch `main` (folder root). Setiap push ke `main` akan memperbarui situs.

## Lisensi

Kode bebas dipakai. Foto, merek, dan data spesifikasi milik Infinix / sumber masing-masing.
