# skill-agen-id

Paket skill agen AI berbahasa Indonesia untuk penjual online, kreator, dan profesional yang bekerja dengan agen AI (Claude Code dan agen sejenis).

Skill di paket ini adalah instruksi kerja tertulis (`SKILL.md`) yang membuat agen AI bekerja dengan disiplin yang bisa diverifikasi: riset sebelum menjawab, hitung total biaya sebelum merekomendasikan platform berbayar, buktikan draf benar-benar tidak terbit, baca balik audiens postingan, bedah referensi sebelum memproduksi video/komik, dan bangun ulang profil multi-akun tanpa menukar akun.

## Untuk siapa

- Penjual online Indonesia yang memakai agen AI untuk riset platform, menyiapkan produk, dan menerbitkan promosi.
- Kreator video dan komik yang ingin gaya karyanya mengikuti referensi terukur, bukan tebakan.
- Profesional yang memelihara profil di beberapa akun.
- Pengembang agen yang ingin contoh skill berbahasa Indonesia yang generik dan bisa dipakai ulang.

## Daftar skill v0.1.0

| Skill | Fungsi |
|---|---|
| [`riset-dulu`](skills/riset-dulu/SKILL.md) | Riset terlebih dahulu sebelum memberi info atau mengeksekusi tugas; pisahkan yang terverifikasi dari yang belum. |
| [`cek-biaya-platform`](skills/cek-biaya-platform/SKILL.md) | Hitung dan verifikasi total biaya platform berbayar dari sumber resmi sebelum merekomendasikan atau mendaftar. |
| [`draf-dan-terbit-toko`](skills/draf-dan-terbit-toko/SKILL.md) | Buat draf produk yang terbukti tidak terbit, unggah berkas dengan aman, dan buktikan peluncuran lewat baca-balik langsung. |
| [`baca-balik-audiens-postingan`](skills/baca-balik-audiens-postingan/SKILL.md) | Verifikasi audiens/visibilitas postingan terhadap audiens yang disetujui; tautan hidup saja tidak cukup. |
| [`video-referensi-dulu`](skills/video-referensi-dulu/SKILL.md) | Bedah video target dan referensi dari frame aslinya, tulis spesifikasi gaya terukur, baru produksi. |
| [`bangun-ulang-profil-multi-akun`](skills/bangun-ulang-profil-multi-akun/SKILL.md) | Bangun ulang profil profesional di beberapa akun: satu akun sekali jalan, identitas terverifikasi, tiap kolom dibaca balik. |
| [`komik-referensi-dulu`](skills/komik-referensi-dulu/SKILL.md) | Ukur komik referensi terbit sebelum membangun bab baru; satu momen per panel, draf kecil diperiksa dulu. |

Setiap folder skill berisi `SKILL.md` dan `examples/contoh-penggunaan.md` (contoh fiktif). Beberapa skill juga membawa lembar isian di `references/`.

## Cara memasang

### Sebagai plugin Claude Code (disarankan)

Repo ini adalah plugin Claude Code sekaligus marketplace-nya sendiri (`.claude-plugin/plugin.json` dan `.claude-plugin/marketplace.json`). Setelah repo ini diterbitkan, pasang dengan:

```
/plugin marketplace add <pemilik>/<repo>
/plugin install skill-agen-id@skill-agen-id
```

Skill lalu tersedia dengan awalan nama plugin, misalnya `/skill-agen-id:riset-dulu`. Untuk mencoba dari salinan lokal tanpa menerbitkan, arahkan Claude Code ke folder repo ini sebagai direktori plugin, atau tambahkan folder ini sebagai marketplace lokal:

```
/plugin marketplace add ./skill-agen-id
/plugin install skill-agen-id@skill-agen-id
```

### Cara manual (agen apa pun)

Salin folder skill yang dibutuhkan ke direktori skill agenmu, misalnya:

```bash
cp -r skills/riset-dulu ~/.claude/skills/
```

Untuk agen lain yang membaca berkas instruksi Markdown, salin isi `SKILL.md` skill yang relevan ke berkas instruksi proyekmu, atau arahkan agen membaca berkas itu di awal tugas. Setiap skill berdiri sendiri; kamu bisa mengambil satu skill tanpa mengambil semuanya. Panduan lebih lengkap: [`docs/cara-pasang.md`](docs/cara-pasang.md).

## Contoh lintas-skill

Folder [`examples/`](examples/) berisi skenario fiktif yang menggabungkan beberapa skill:

- [`contoh-penjual-online-fiktif.md`](examples/contoh-penjual-online-fiktif.md) — riset platform, cek biaya, draf produk, dan baca-balik audiens promosi.
- [`contoh-kreator-fiktif.md`](examples/contoh-kreator-fiktif.md) — produksi video dan komik yang dimulai dari referensi terukur.
- [`contoh-profil-profesional-fiktif.md`](examples/contoh-profil-profesional-fiktif.md) — membangun ulang profil di dua akun dengan verifikasi per kolom.

Semua nama, toko, dan angka dalam contoh adalah karangan untuk ilustrasi.

## Struktur repo

```
skill-agen-id/
├── .claude-plugin/
│   ├── plugin.json          # manifes plugin Claude Code
│   └── marketplace.json     # katalog marketplace (repo ini)
├── skills/
│   └── <nama-skill>/
│       ├── SKILL.md         # instruksi skill
│       ├── examples/        # contoh penggunaan fiktif
│       └── references/      # lembar isian (bila ada)
├── examples/                # contoh lintas-skill fiktif
├── docs/                    # panduan pemasangan dan penambahan skill
├── README.md
├── LICENSE
├── THIRD_PARTY_NOTICES.md
├── CONTRIBUTING.md
└── CHANGELOG.md
```

Struktur `skills/` bersifat modular: skill baru ditambahkan sebagai folder baru di `skills/` tanpa mengubah skill yang ada (lihat [`docs/menambah-skill.md`](docs/menambah-skill.md)).

## Lisensi

MIT — lihat [`LICENSE`](LICENSE). Paket ini tidak memuat kode atau konten pihak ketiga; lihat [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

## Catatan

Ini proyek komunitas independen. Paket ini bukan produk resmi Anthropic dan tidak berafiliasi dengan Anthropic; nama Claude dan Claude Code adalah merek dagang pemiliknya. Nama platform lain yang disebut dalam skill (misalnya marketplace dan platform profil profesional) adalah merek dagang pemiliknya masing-masing dan disebut hanya sebagai contoh konteks kerja. Biaya dan aturan platform berubah dari waktu ke waktu — skill di paket ini justru mewajibkan verifikasi ulang ke sumber resmi sebelum bertindak.

Kontribusi diterima — baca [`CONTRIBUTING.md`](CONTRIBUTING.md).

---

## English summary

**skill-agen-id** is an Indonesian-language pack of AI agent skills for online sellers, creators, and professionals working with AI agents (Claude Code and similar). Each skill is a standalone `SKILL.md` instruction file with a fictional usage example. The pack teaches verifiable working discipline: research before answering (`riset-dulu`), verify the full cost of a paid platform from official sources before recommending it (`cek-biaya-platform`), prove store drafts are truly unpublished and launches complete via live read-backs (`draf-dan-terbit-toko`), read back post audiences against the approved audience (`baca-balik-audiens-postingan`), dissect reference videos frame-by-frame before producing (`video-referensi-dulu`), rebuild professional profiles across accounts safely (`bangun-ulang-profil-multi-akun`), and measure a published comic reference before building new chapters (`komik-referensi-dulu`).

Install as a Claude Code plugin via `/plugin marketplace add <owner>/<repo>` then `/plugin install skill-agen-id@skill-agen-id`, or copy any `skills/<name>/` folder into your agent's skills directory. Licensed under MIT. This is an independent community project, not an official Anthropic product.
