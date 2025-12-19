# Analisis Refactoring SOLID - Sistem Validasi Registrasi

Laporan ini menganalisis pelanggaran prinsip desain pada kode awal dan bagaimana refactoring memperbaiki struktur tersebut.

## 1. Analisis Pelanggaran Prinsip SOLID

Dalam kode sebelum refactoring, ditemukan tiga pelanggaran utama:

* **Single Responsibility Principle (SRP):** Kelas `ValidatorManager` bertindak sebagai *God Class* karena menangani semua jenis validasi (SKS dan Prasyarat) sekaligus. Hal ini membuat kelas sulit dipelihara karena memiliki lebih dari satu alasan untuk berubah.
* **Open/Closed Principle (OCP):** Kode menggunakan logika `if/else` yang kaku. Jika ada aturan validasi baru, kita harus memodifikasi kode sumber utama. Seharusnya, sistem terbuka untuk penambahan fitur baru tanpa mengubah kode yang sudah ada.
* **Dependency Inversion Principle (DIP):** Logika registrasi bergantung langsung pada implementasi validasi yang spesifik (konkrit), bukan pada sebuah antarmuka atau kontrak (abstraksi). Ini membuat sistem menjadi kaku dan sulit untuk dikembangkan secara modular.

## 2. Solusi Refactoring

Untuk memperbaiki masalah di atas, dilakukan langkah-langkah berikut:
1. **Abstraksi:** Membuat *interface* `IValidationRule` sebagai kontrak standar untuk semua aturan.
2. **Modularitas:** Memisahkan setiap aturan validasi (`SksLimitRule`, `PrerequisiteRule`, `JadwalBentrokRule`) ke dalam kelasnya masing-masing.
3. **Dependency Injection:** Menggunakan kelas `RegistrationService` yang menerima daftar aturan melalui *constructor*, sehingga kita bisa menambah atau menghapus aturan tanpa mengubah logika utama layanan tersebut.

## 3. Kesimpulan
Dengan menerapkan prinsip SOLID, kode menjadi lebih fleksibel. Kita berhasil membuktikan prinsip **OCP** dengan menambahkan aturan `JadwalBentrokRule` tanpa menyentuh sedikitpun kode di dalam `RegistrationService`.