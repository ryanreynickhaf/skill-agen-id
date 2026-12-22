# Cara memasang skill-agen-id

Ada tiga cara memakai paket ini, dari yang paling rapi sampai yang paling manual. Semua cara memakai berkas yang sama di `skills/`.

## 1. Sebagai plugin Claude Code

Repo ini adalah plugin Claude Code sekaligus marketplace-nya sendiri. Manifes plugin ada di `.claude-plugin/plugin.json` dan katalog marketplace di `.claude-plugin/marketplace.json`, dengan entri plugin menunjuk ke akar repo (`"source": "./"`) dan daftar skill menunjuk ke folder `skills/<nama-skill>`.

Setelah repo diterbitkan di GitHub:

```
/plugin marketplace add <pemilik>/<repo>
/plugin install skill-agen-id@skill-agen-id
```

Dari salinan lokal (misalnya untuk mencoba sebelum menerbitkan, atau untuk pengembangan):

```
/plugin marketplace add ./skill-agen-id
/plugin install skill-agen-id@skill-agen-id
```

Setelah terpasang, setiap skill tersedia dengan awalan nama plugin, misalnya `/skill-agen-id:riset-dulu`, dan agen juga bisa memuat skill yang relevan secara otomatis berdasarkan `description` di frontmatter-nya.

Untuk memvalidasi manifes dan frontmatter skill secara lokal sebelum menerbitkan, gunakan perintah validasi plugin Claude Code terhadap folder repo ini, lalu perbaiki setiap temuan yang ditunjuk validator.

## 2. Menyalin folder skill (Claude Code tanpa plugin)

Salin folder skill yang dibutuhkan ke direktori skill pengguna atau proyek:

```bash
# untuk semua proyek pengguna ini
cp -r skills/riset-dulu ~/.claude/skills/

# atau hanya untuk satu proyek
mkdir -p .claude/skills
cp -r skills/cek-biaya-platform .claude/skills/
```

Folder `examples/` dan `references/` ikut tersalin bersama skill-nya; lembar isian di `references/` dirujuk dari `SKILL.md` dengan path relatif.

## 3. Agen lain / cara manual penuh

Setiap skill adalah satu berkas Markdown `SKILL.md` yang berdiri sendiri. Untuk agen yang membaca berkas instruksi:

- Salin isi `SKILL.md` skill yang relevan ke berkas instruksi proyekmu, atau
- Arahkan agen membaca berkas `SKILL.md` itu di awal tugas, misalnya: "Baca `skills/draf-dan-terbit-toko/SKILL.md` dan ikuti skill itu untuk tugas ini."

Frontmatter `name` dan `description` di bagian atas `SKILL.md` memberi tahu agen kapan skill itu relevan; isi di bawahnya adalah instruksinya. Abaikan frontmatter bila agenmu tidak memakainya — instruksinya tetap utuh.

## Memilih skill

- Mulai dari `riset-dulu` sebagai payung untuk tugas yang bergantung pada fakta.
- Tambahkan skill khusus sesuai tugas: platform berbayar → `cek-biaya-platform`; produk toko → `draf-dan-terbit-toko`; postingan sosial → `baca-balik-audiens-postingan`; video kanal → `video-referensi-dulu`; profil multi-akun → `bangun-ulang-profil-multi-akun`; komik → `komik-referensi-dulu`.
- Baca `examples/contoh-penggunaan.md` di folder skill untuk melihat bentuk penerapannya (semua contoh fiktif).
