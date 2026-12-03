# Analisi Prinsip SOlID di Aset-Pinjam 

## 1. SRP (Single Responsibility Principle)
Prinsip ini terdapat pada kelas KatalogAset yang bertanggung jawab untuk mengelola kumpulan data aset,seperti menambah method `tambah()`,menmapilkan seluruh aset dan method `cari()`
## 2. ISP (Interface Segregation Principle)
Prinsip ISP penerapannnya terdapat pada `DapatDipinjam` yang berapa dipackage `id.ac.asetpinjam.kontrak`.Interface cuma memiliki satu method yaitu `dapatDipinjam()` . 
## 3. OCP (Open/closed Principle)
Prinsip OCP terdapat pada kelas Aset dan turunannya yaitu `Laptop.java` , `Ruang.java` , dan  `AlatLab`.Setiap jenis aset mempunyai implementasi `hitungDenda()`.
