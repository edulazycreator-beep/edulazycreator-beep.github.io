# edulazycreator-beep.github.io

Landing page profil GitHub — tema **gelap monokrom dengan aksen merah** (dark/red), satu file, tanpa build step.

**Live:** https://edulazycreator-beep.github.io/

## Stack

- HTML5 semantik — seluruh CSS di dalam `<style>`, JS di dalam `<script>` (satu file `index.html`)
- CSS custom properties untuk semua warna, ukuran, radius, dan durasi
- Vanilla JavaScript (IntersectionObserver, event delegation untuk menu mobile)
- Font: **Host Grotesk** (fallback Space Grotesk) via Google Fonts — tanpa serif
- Tanpa framework, tanpa bundler, tanpa dependency runtime

## Token warna

| Variable | Nilai | Kegunaan |
|---|---|---|
| `--bg` | `#0A0A0C` | latar halaman |
| `--surface` | `#121315` | kartu |
| `--elevated` | `#18191C` | kartu saat hover / nav pill |
| `--line` | `#222325` | garis 1px |
| `--text` | `#FAF8F9` | judul & teks utama |
| `--muted` | `#8C8C91` | body copy |
| `--faint` | `#5E5E63` | label kapital |
| `--glow` | `#C8303A` | radial-gradient lembut (hero, kartu unggulan, CTA) |
| `--cta` / `--cta-ink` | `#EFEDEF` / `#040404` | tombol utama |

Merah hanya dipakai sebagai gradient lembut (opacity .18–.35) dan garis tipis — tidak ada ungu, cyan, atau biru.

## Struktur halaman

1. Nav kaca gelap (`backdrop-filter: blur(12px)`) + menu mobile yang berfungsi (`aria-expanded`, tutup saat link diklik / Escape)
2. Hero tengah — chip status berdenyut, H1 dua baris, dua tombol pill, panel status bergaya terminal
3. Marquee stack (berhenti otomatis pada `prefers-reduced-motion`)
4. `01 / Profil` — 2 paragraf + 4 metrik angka tabular
5. `02 / Proyek` — bento 8 kartu (radio-nusantara sebagai kartu unggulan berglow)
6. `03 / Stack` — 6 baris bernomor monokrom
7. `04 / Cara kerja` — 3 langkah
8. FAQ akordeon 4 item (`<details>`, hanya satu terbuka)
9. CTA akhir dengan glow merah kedua
10. Footer ringkas + tautan kembali ke atas

## Fitur teknis

- Mobile-first: dirancang di 375px, breakpoint 768px dan 1120px, tanpa horizontal scroll
- Skip-link, `:focus-visible` jelas, kontras teks ≥ 4.5:1
- Scroll-reveal 220ms dengan IntersectionObserver; dimatikan saat `prefers-reduced-motion: reduce`
- Tidak ada layout shift: tidak ada gambar hero (mockup panel dibuat dengan HTML/CSS), font `display=swap`
- `theme-color` `#0A0A0C`, meta description + Open Graph diperbarui

## Cara preview lokal

Karena semuanya satu file statis, cukup buka langsung atau jalankan server sederhana:

```bash
# opsi 1 — Python
python3 -m http.server 8080
# buka http://localhost:8080

# opsi 2 — Node
npx serve .
```

Untuk memeriksa responsif di browser: buka DevTools → Toggle device toolbar → 375px, 768px, 1120px.

## Deploy

Branch `main` → GitHub Pages (user site, source: `main` / root). Setiap push ke `main` memicu build Pages otomatis; tidak ada langkah build yang perlu dijalankan.

**Catatan:** `assets/style.css` dan `assets/script.js` dari tema lama sudah dihapus. Jangan menambahkan stylesheet atau script eksternal lagi — semua gaya dan perilaku ada di `index.html`.
