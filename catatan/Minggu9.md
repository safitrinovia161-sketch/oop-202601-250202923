# Catatan Minggu 9 : Exception Handling

## Yang saya kerjakan
Pada minggu ke-9 saya memperbaiki beberapa exception dan melengkapi method `ubahStatus` untuk mengatur perpindahan status peminjaman ,serta method `ajukan`untuk memeriksa bentrok jadwal dan kuota laptop sebelum data ditambahkan. 

## Keputusan desain
Saya memutuskan peminjaman dengan status `DIAJUKAN` belum dihitung sebagai pemakaian kuota laptop karena peminjaman tersebut belum disetujui.Kuota hanya dihitung pada peminjaman dengan status `DISETUJUI` dan `DIPINJAM`.Peminjaman yang berstatus DITOLAK atau DIBATALKAN tidak dianggap menggunakan jadwal karena proses peminjamannya sudah tidak dilanjutkan.

## Kendala
Kendalanya menentukan perpindahan status peminjaman yang diperbolehkan dan saat pengujian ada perpindahan  ststus yang seharusnya valid tapi malah ditolak oleh program.Saya mengatasinya dengan memeriksa kembali aturan perpindahan status kemudian memperbaiki kondisi pada method `bolehPindahke()`.
## Penggunaan AI
- Alat yang dipakai: ChatGPT dan cloud ai
- Bagian yang dibantu AI: Memahami konsep Expection Handling ,memeriksa aturan perpindahan status serta membantu mencari penyebab kegagalan pada pengujian.
- Prompt utama:
1. Bagaimana cara membuat expection ketika perpindahan status peminjaman tidak sesuai dengan aturan.
2. Bantu periksa penyebab pengujian perpindahan status peminjaman gagal dan bagaimana cara memperbaikinya.
- Yang saya ubah atau tolak dari saran AI, dan alasannya: Penggunaan `getId ()` lalu saya ganti dengan `id()` karena kelas peminjaman menggunakan record.
- Satu hal yang saya pahami lebih baik sekarang: Exception Handling tidak hanya digunakan untuk menampilkan pesan kesalahan, tetapi juga untuk mencegah proses yang tidak sesuai aturan dan menjaga agar data tetap konsisten.