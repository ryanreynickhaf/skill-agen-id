# Berkontribusi ke skill-agen-id

Terima kasih sudah mau berkontribusi. Paket ini berisi skill agen berbahasa Indonesia yang generik, terverifikasi, dan aman dipakai siapa pun. Panduan ini menjaga standar itu.

## Cara berkontribusi

1. Buka issue dulu untuk usulan skill baru atau perubahan besar, supaya arahnya disepakati sebelum menulis.
2. Fork repo ini, buat cabang (branch) dengan nama singkat, misalnya `skill/cek-stok` atau `perbaiki/riset-dulu`.
3. Buat perubahanmu mengikuti standar di bawah.
4. Buka pull request (PR) dengan penjelasan: skill apa yang berubah, kenapa, dan bagaimana kamu mengujinya (misalnya dipakai pada tugas nyata atau skenario contoh).
5. PR ditinjau pemelihara. Perubahan kecil yang jelas (typo, tautan rusak) bisa langsung PR tanpa issue.

## Standar skill baru

Setiap skill adalah folder `skills/<nama-skill>/` berisi:

- `SKILL.md` dengan frontmatter `name` (kebab-case, sama dengan nama folder) dan `description` (satu-dua kalimat: apa yang dilakukan skill dan kapan memakainya).
- `examples/contoh-penggunaan.md` berisi contoh penggunaan **fiktif**, ditandai jelas di bagian atas berkas.

Skill yang diterima harus memenuhi semua ini:

- **Generik.** Ditulis untuk pengguna agen AI Indonesia mana pun. Tanpa nama orang, nama toko/klien, alamat email, path berkas pribadi, nama server atau perkakas internal, dan tanpa instruksi yang hanya berlaku di satu lingkungan kerja tertentu.
- **Substansi metodologi, bukan hafalan angka.** Bila skill menyebut biaya, fee, atau aturan platform, wajib memerintahkan verifikasi ulang ke sumber resmi terkini — jangan menanam angka yang cepat basi sebagai kebenaran.
- **Bisa diverifikasi.** Langkah skill harus menghasilkan bukti yang bisa diperiksa (pembacaan balik, sumber bernama, lembar isian terisi), bukan sekadar "sudah dikerjakan".
- **Contoh fiktif.** Semua contoh memakai nama, toko, dan angka karangan, ditandai sebagai contoh fiktif. Jangan memakai data pelanggan, tangkapan layar akun nyata, atau angka penjualan asli.
- **Bahasa Indonesia yang jelas.** Tulis dengan kalimat perintah yang konkret. Istilah teknis Inggris boleh dipakai bila memang istilah bakunya, jelaskan saat pertama muncul.
- **Karya sendiri atau berlisensi jelas.** Jangan menyalin skill, teks, atau kode pihak ketiga tanpa lisensi yang mengizinkannya. Adaptasi dari karya berlisensi terbuka wajib mencantumkan atribusi dan lisensi aslinya di `THIRD_PARTY_NOTICES.md` dalam PR yang sama.
- **Aman.** Skill tidak boleh memerintahkan agen meminta kata sandi lewat chat, melewati verifikasi identitas, atau menerbitkan sesuatu tanpa persetujuan pengguna. Langkah yang tidak bisa dibatalkan (pembayaran, penerbitan, penghapusan) wajib punya gerbang persetujuan eksplisit.

## Standar perbaikan skill yang ada

- Jaga perilaku yang sudah terbukti; jelaskan di PR perilaku apa yang berubah dan kenapa.
- Perbarui contoh dan lembar `references/` yang terkait dalam PR yang sama.
- Tambahkan entri di `CHANGELOG.md` pada bagian "Belum dirilis".

## Proses peninjauan

- Pemelihara memeriksa: kegenerikan, ketiadaan data pribadi, kejelasan langkah verifikasi, dan kesesuaian contoh fiktif.
- PR yang memuat data pribadi, path internal, atau materi pihak ketiga tanpa atribusi akan diminta diperbaiki sebelum digabung.
- Skill baru juga perlu didaftarkan: tambahkan barisnya di tabel skill `README.md` dan path-nya di `.claude-plugin/plugin.json`.

## Lisensi kontribusi

Dengan mengirim PR, kamu menyetujui kontribusimu dilisensikan di bawah lisensi MIT proyek ini.
