# Catatan Minggu 6  UML dan SOLID 

## Yang saya kerjakan
Pada minggu keenam saya mengerjakan  dua diagram UML yaitu Class Diagram dan Sequence Diagram.ntuk sistem Aset-Pinjam. Class Diagram dibuat dari kode yang sudah ada di `core/src/main/java`.Sedangkang Sequence Diagram pengajuan peminjaman dengan dua skenario yaitu sukses dan bentrok menggunakan fragmen `alt`.
## Keputusan desain
 Pada pembuatan Class Diagram saya menggunakan class yang sudah ada dalam kode program sebelumnya.Untuk hubungan antar kelas menggunakan inheritance pada kelas `Laptop`,`Ruang`,dan `AlatLab` karena merupakan turunan kelas Aset.Sementara pada Class Sequence Diagram saya memilih kelas `JadwalPeminjaman `sebagai bagian utama yang menangani proses pengajuan peminjaman. Untuk prinsip Solid saya memilih : 
- SRP : diterapkan pada kelas `KatalogAset` yang mempunyai tanggung jawab mengelola dan mencari data aset.
- ISP : melalu Interface `DapatDipinjam` yang hanya menyediakan method `bisaDipinjam()` sesuai kebutuhan kelas aset.

## Kendala
Kendala yang saya alami yaitu memahami hubungan antarkelas dan menentukan relasi yang tepat dalam Class Diagram.Saya juga harus mengecek ulang struktur kode yang sudah dibuat supaya tidak berbeda dengan implementasi program.

## Penggunaan AI
- Alat yang dipaka:ChatGPT dan Cloud AI
- Bagian yang dibantu AI:  Membantu memahami pembuatan Class Diagram dan Sequence Diagram 
- Prompt utama: Buatkan class Diagram dan Sequence  berdasarkan kode Java Aset-Pinjam sesuai dengan ketentuan tugas Minggu 6, serta jelaskan penerapan prinsip SOLID yang terlihat pada kode.

- Yang saya ubah atau tolak dari saran AI, dan alasannya: Saya menyesuaikan isi diagram dengan kode program yang sudah saya buat.Saya mengahapus yang tidak perlu pada diagram supaya lebih rapi dan mudah dibaca.
- Satu hal yang saya pahami lebih baik sekarang: Saya lebih paham bagaimana menggambarkan hubungan antar kelas menggunakan UML.


## Kuis tanpa AI:
 ### 1. perbedaan aggregation dan composition 

 Aggregation dan composition sama-sama hubungan memiliki bedanya pada kondisi  bagian saat pemiliknya dihapus.Aggregation masih bisa berdiri sendiri ketika objek utamanya tidak ada.Sedangkan Composition bagian ikut menghilang ketika objek utamanya tidak ada.
 ### 2. mengapa OCP memudahkan pengembangan

 Karena OCP merupakan prinsip kode yang terbuka untuk penambahan fitur baru ,tetapi tidak perlu mengubah kode yang sudah ada.Contohnya kelas Aset memiliki method abstrak hitungDenda(). Kemudian kelas Laptop, Ruang, dan AlatLab memiliki perhitungan denda masing-masing.
 ### 3.  mengapa DIP meningkatkan testability.

 DIP meningkatkan testability karena kelas bergantung pada interface atau abstraksi,bukan langsung pada kelas konkret.
 