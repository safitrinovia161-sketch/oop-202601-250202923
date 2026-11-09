# Catatan Minggu 4 Polymorphism

## Yang saya kerjakan
Pada minggu ini,saya menerapkan Polymorphism pada Aset-Pinjam,melengkapi method `hitungDenda(int hari)` pada class Aset dan melakukan override pada tiga subclass ,setiap jenis aset memiliki pengali denda yang berbeda yaitu `Ruang.java` 1x,`Laptop.java` 2x, dan `AlatLab.java` 4x dari tarif varian dikalikan dengan jumlah hari keterlambatan.Pada class `KatalogAset.java`  saya membuat method pencarian yaitu ada `cari(String kata)` dan `cari(String kata, JenisAset jenis)`
## Keputusan desain
Saya menggunakan override method `hitungDenda(int hari)` pada setiap subclass supaya setiap jenis aset memiliki perhitungan denda yang berbeda.Untuk pencarian saya menggunakan method `cari(kata,jenis)`.

## Kendala
- Kendala yang saya alami di minggu 3 yaitu penerapan override pada method hitungDenda(int hari) di subclass.Sempat error pada pemanggilan Varian dan penulisan kode.

## Penggunaan AI
- Alat yang dipaka:ChatGPT 
- Bagian yang dibantu AI: Membantu memeriksa bagian yang erorr , dan memeriksa kode pada Ruang.java,Laptop Java ,dan AlatLab ,serta katalog.Aset memahami penerapan  
- Prompt utama: 
- Bagaimana cara menerapkan plymorphism pada class Aset tiga subclass untuk menhitung denda masing-masing jenis?
- Mengapa terjadi eror ketika saya menambahkan super ?
- Cara membuat method cari(kata,jenis ) agar pencarian tidak membedakan huruf besar dan kecil
- Yang saya ubah atau tolak dari saran AI, dan alasannya: Saya menyesuaikan kode yang diberikan AI dengan ketentuan  tugas dan aturan pada Aset-Pinjam. 
- Satu hal yang saya pahami lebih baik sekarang: Memahami Polymorphism method nama yangsama memiliki perilaku berbeda pada setiap subclass melalui proses overriding dan perhitungan denda setiap jenis aset dapat dibuat berbeda tanpa harus mengubah pemanggilan method dari class induk

