# Catatan Minggu 5 Abstraksi 

## Yang saya kerjakan
Pada minggu ke 5 penerapan konsep abstraksi ,saya melakukan perbaikan pada class `Aset.java` dengan menerapkan abstract class dan method yang digunakan oleh class turunan.Menerapkan interface AturanDenda pada class `DendaFlat.java`dan `DendaProgresif` dengan menggunakan rumus progresif.
## Keputusan desain
 Saya menggunakan abstract class Aset karena  memiliki atribut/method umum yang digunakan oleh class turunan.Method `hitungDenda()`dibuat abstract agar setiap subclass bisa melakukan method overriding sesuai dengan jenis asetnya.Saya menggunakan interface `AturanDenda` sebagai perjanjian diterapkan oleh class `DendaFlat`  dan `DendaProgresif` , perhitungan denda progresif memakai rumus denda flat ditambah kenaikkan berdasarkan jumlah hari keterlambatan supaya denda semakin meningkat.
## Kendala
- Kendala dalam memahami perubahan class biasa menjadi abstract class serta menyesuaikan method abstrak dengan subclass pada minggu sebelumnya.Kesulitan dalam menerapkan interface `AturanDenda` dan menentukan rumus perhitungan dengan progresif .Untuk mengatasinya saya memeriksa struktur classnya,penggunaan dan implements.

## Penggunaan AI
- Alat yang dipaka:ChatGPT 
- Bagian yang dibantu AI: Membantu memahami penerapan abstract class,abstract method HitungDenda() ,dan method bisaDipinjam() pada Class Aset.java.Implementasi interface AturanDenda yaitu Class `DendaFlat.java` dan `DendaProgresif.java` 
- Prompt utama: 
- Pada kode Aset.java isi dengan bisaDipinjam() lalu jadikan abstract dan di DendaFlat.java dan DendaProgresif.java implementasikan AturanDenda.
- Mencari bagian yang eror pada Aset.java 
- Yang saya ubah atau tolak dari saran AI, dan alasannya: Saya mempertahankan atribut, konstruktor, getter, dan setter yang sudah dibuat sebelumnya agar penerapan abstraction tidak mengganggu konsep encapsulation dan inheritance dari minggu sebelumnya.
- Satu hal yang saya pahami lebih baik sekarang: aya lebih memahami perbedaan abstract class dan interface. Abstract class dapat digunakan sebagai class induk yang memiliki atribut dan method bersama, sedangkan interface digunakan untuk menetapkan aturan method yang harus diimplementasikan oleh class yang menggunakannya.