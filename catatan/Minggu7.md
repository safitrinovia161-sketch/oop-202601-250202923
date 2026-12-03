# Catatan Minggu 7 Koleksi 

## Yang saya kerjakan
Saya pada minggu ketujuh melengkapi empat method pada `JadwalPeminjaman` untuk mengelola data peminjaman aset dan memeriksa jadwal peminjaman yang bentrok, mengurutkan data berdasarkan waktu mulai, mengelompokkan peminjaman berdasarkan kode aset, serta menghapus data berdasarkan ID.
## Keputusan desain
Saya memilih menggunakan List sebagai penyimpanan utama kerena lebih mudah dikelola.Saya menggunakan Map untuk mengelempokkan data peminjaman berdasarkan kode aset serta Comparator untuk mengurutkan jadwal berdasarkan waktu mulai.Dua peminjaman yang memiliki waktu selesai dan mulai yang sama tidak dianggap bentrok karena tidak tumpang tindih waktu.
## Kendala
- Kendala yang saya alami sempat mengalami kesalan dalam menentukan method untuk mengambil kode aset.Awalnya saya menggunakan `getKodeAset()` setelah melihat class Peminjaman ,kode aset ternyata diambil melalui `getAset`() dan `getKode`.

## Penggunaan AI
- Alat yang dipaka:ChatGPT dan Cloud AI
- Bagian yang dibantu AI: Membantu melengkapi todo dan memberikan contoh penyelesaian ketika mengalami eror pada kode 
- Prompt utama: Lengkapi kode yang Todo minggu 7 dan coba cek kode apakah terjadi kesalan.

- Yang saya ubah atau tolak dari saran AI, dan alasannya:  Saya mengubah penggunaan `getKodeAset` menjadi `getAset` dan `getKode` karena pada class Peminjaman tidak terdapat method `getKodeAset()`. Saya menyesuaikan dengan struktur class yang sudah tersedia.
- Satu hal yang saya pahami lebih baik sekarang: Saya memahami cara memeriksa jadwal yang bertabrakan berdasarkan waktu serta pengelompokkan data peminjaman.

## Hasil Pengujian 

```
PS D:\OOP\oop-202601-250202923> mvn -pl core -Dtest=Minggu07JadwalTest test
[INFO] Scanning for projects...
[INFO] Loaded 24726 auto-discovered prefixes for remote repository central (prefixes-central.txt)
[INFO] 
[INFO] ---------------------< id.ac.upb:asetpinjam-core >----------------------
[INFO] Building Aset-Pinjam Core (minggu 1-11) 0.1.0
[INFO]   from pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] Loaded 64 auto-discovered prefixes for remote repository apache.snapshots (prefixes-apache.snapshots.txt)
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ asetpinjam-core ---
[INFO] Copying 0 resource from src\main\resources to target\classes
[INFO] Copying 1 resource from src\main\resources to target\classes
[INFO] 
[INFO] --- compiler:3.14.1:compile (default-compile) @ asetpinjam-core ---
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ asetpinjam-core ---
[INFO] skip non existing resourceDirectory D:\OOP\oop-202601-250202923\core\src\test\resources
[INFO] 
[INFO] --- compiler:3.14.1:testCompile (default-testCompile) @ asetpinjam-core ---
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] --- surefire:3.5.6:test (default-test) @ asetpinjam-core ---
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running id.ac.upb.asetpinjam.Minggu07JadwalTest
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.188 s -- in id.ac.upb.asetpinjam.Minggu07JadwalTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  4.208 s
[INFO] Finished at: 2026-12-03T11:36:22+07:00
[INFO] ------------------------------------------------------------------------

```
