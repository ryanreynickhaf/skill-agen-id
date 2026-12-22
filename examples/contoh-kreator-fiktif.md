# Contoh lintas-skill: kreator video dan komik

> **Contoh fiktif.** Semua nama kanal, komik, dan angka pengukuran dalam contoh ini karangan untuk ilustrasi, bukan data nyata.

Skenario ini menggabungkan dua skill: `video-referensi-dulu` dan `komik-referensi-dulu`, dengan `riset-dulu` sebagai payungnya.

## Ceritanya

Kreator fiktif menjalankan kanal edukasi "Lembar Contoh" dan juga membuat komik web pendamping. Ia meminta agen: "Buatkan video episode baru dengan gaya kanalku, dan bab komik lanjutannya mengikuti komik referensi yang biasa kupakai."

## Alur kerja agen

1. **`video-referensi-dulu`** — Agen tidak langsung menulis naskah. Ia menonton tiga video terbaru kanal target dari frame aslinya dan mengukur: kartu teks mendominasi, bab pertama masuk sebelum detik ke-45, narasi sekitar 140 kata per menit, teks dua baris di area aman bawah. Spesifikasi gaya ditulis dengan bukti frame per batas.
2. Agen membangun contoh 60 detik dari bab pembuka, memeriksa frame tiap jenis adegan terhadap spesifikasi, dan menyerahkannya untuk putusan kreator. Judul dan thumbnail menunggu putusan itu.
3. **`komik-referensi-dulu`** — Untuk komiknya, agen membuka bab referensi yang disediakan kreator dan mengukur lebar kolom, jarak panel, penempatan balon, dan batas kata per balon sebelum panel apa pun dibuat.
4. Naskah bab dipecah satu momen per panel; strip kecil 6 panel dibangun dan diperiksa pada ukuran penuh. Satu balon menutupi wajah — dipindah ke ruang kosong — sebelum bab penuh dibangun.
5. Kreator memberi putusan atas contoh video dan strip komik. Revisi dimulai dari daftar celah terhadap spesifikasi, bukan dari tebakan gaya baru.

## Pelajaran dari skenario

- Gaya tidak disimpulkan dari thumbnail atau ingatan; diukur dari frame dan halaman aslinya.
- Contoh kecil (60 detik, 6 panel) menanggung risiko gaya sebelum produksi penuh.
- Putusan atas karya utama datang sebelum keputusan kemasan (judul, thumbnail, waktu terbit).
