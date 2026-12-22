# Menambah skill baru

Struktur paket ini modular: setiap skill adalah folder mandiri di `skills/`. Menambah skill tidak mengubah skill yang sudah ada.

## Langkah menambah skill

1. Buat folder `skills/<nama-skill>/` dengan nama kebab-case berbahasa Indonesia yang menggambarkan tugasnya, misalnya `skills/cek-stok-toko/`.
2. Tulis `skills/<nama-skill>/SKILL.md` dengan frontmatter:

   ```markdown
   ---
   name: cek-stok-toko
   description: Satu-dua kalimat tentang apa yang dilakukan skill ini dan kapan memakainya.
   ---
   ```

   Nilai `name` harus sama dengan nama folder. Isi skill ditulis sebagai instruksi kerja yang konkret: kapan skill berlaku, langkahnya, gerbang persetujuan untuk langkah yang tidak bisa dibatalkan, dan bukti apa yang membuktikan pekerjaan selesai.
3. Tambahkan `skills/<nama-skill>/examples/contoh-penggunaan.md` berisi skenario fiktif, ditandai jelas sebagai contoh fiktif di bagian atas berkas.
4. Bila skill butuh lembar isian atau daftar periksa, letakkan di `skills/<nama-skill>/references/` dan rujuk dari `SKILL.md` dengan path relatif (`references/<nama-berkas>.md`).
5. Daftarkan skill baru:
   - tambahkan barisnya di tabel skill pada `README.md` (fungsi satu baris),
   - tambahkan `"./skills/<nama-skill>"` ke daftar `skills` di `.claude-plugin/plugin.json`,
   - tambahkan entri di `CHANGELOG.md` pada bagian "Belum dirilis".
6. Periksa kebersihan skill baru sebelum mengajukan: tanpa nama orang/toko nyata, tanpa email, tanpa path berkas pribadi, tanpa nama perkakas internal, dan tanpa angka biaya/aturan yang disajikan sebagai kebenaran tetap — angka semacam itu harus disertai perintah verifikasi ulang ke sumber resmi.

Standar lengkapnya ada di [`CONTRIBUTING.md`](../CONTRIBUTING.md).
