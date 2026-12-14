# Claude Skills untuk Affiliate & Konten (Bahasa Indonesia)

Skill Claude Code / Claude Desktop berbahasa Indonesia untuk mengelola konten affiliate Shopee dan sosmed: scan video, cocokkan link, buat caption per platform, jadwal harian, cek siap upload, dan laporan performa.

> English: Indonesian-language Claude skills for running a Shopee/TikTok affiliate content pipeline (video inventory, link matching, per-platform captions, scheduling, reporting). Plus a curated list of popular open-source agent skills.

## Skill di repo ini

| Skill | Fungsi |
|---|---|
| [`affiliate-manager-id`](skills/affiliate-manager-id/SKILL.md) | Alur ringan: judul, deskripsi, link, jadwal, dan rekap untuk beberapa akun sosmed |
| [`affiliate-content-scheduler`](skills/affiliate-content-scheduler/SKILL.md) | Sistem lengkap berbasis Google Sheet: inventaris video, pencocokan link, kalender 20 konten/hari, aturan anti-klaim palsu, laporan dan optimasi |

## Cara pakai

1. Salin folder skill ke `~/.claude/skills/` (Windows: `C:\Users\<nama>\.claude\skills\`).
2. Buka `SKILL.md`, ganti semua placeholder `<...>` (ID spreadsheet, ID affiliate, nama brand, folder video) dengan milikmu.
3. Mulai ulang Claude, lalu minta: "scan affiliate", "buat jadwal 20 konten", atau "laporan mingguan".

## Aturan yang dipakai di skill

- Jangan mengarang klaim produk, harga, rating, atau testimoni.
- Pakai link affiliate persis seperti yang diberikan.
- Status "published" hanya dengan bukti.
- Jangan menyentuh saldo, pembayaran, atau pengaturan akun.

## Skill open-source populer lain

Bukan milik repo ini, semuanya dimiliki penulis aslinya dan memakai lisensinya masing-masing. Kunjungi repo aslinya.

| Repo | Isi |
|---|---|
| [anthropics/skills](https://github.com/anthropics/skills) | Repo skill resmi dari Anthropic |
| [obra/superpowers](https://github.com/obra/superpowers) | Kerangka skill dan metodologi pengembangan software |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Panduan desain UI/UX |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Kosakata desain untuk agen coding |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | Jawaban agen lebih ringkas, hemat token |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | Edit dan render video dari HTML |
| [browser-use/video-use](https://github.com/browser-use/video-use) | Edit video lewat percakapan |
| [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) | CLI otomasi browser untuk agen |
| [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | Skill untuk Gemini API |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | Skill marketing: CRO, copywriting, SEO |

## Kontribusi

Issue dan pull request diterima, terutama untuk platform lain (Lazada, Tokopedia, Reels, Shorts) dan perbaikan bahasa.

## Lisensi

MIT untuk skill di folder `skills/`. Lihat [LICENSE](LICENSE).