# 📚 University Teaching Schedule Manager (Project UTS)

*(Scroll down for Indonesian version / Gulir ke bawah untuk versi Bahasa Indonesia)*

## 🇬🇧 English Version

### About This Project
This project was developed as a Midterm Exam (UTS) assignment for the Data Structures & Object-Oriented Programming (OOP) course. It is a Java-based console application designed to model and manage the core academic relationship between Lecturers (Dosen), Subjects (Mata Kuliah), and their Teaching Schedules (Jadwal Mengajar).

### Architecture & Logic
The codebase strictly adheres to the fundamental principles of **Object-Oriented Programming (OOP)** in Java. It highlights the use of:
1. **Encapsulation:** Protecting class properties (Dosen ID, Subject Name, etc.) and exposing them through getter and setter methods.
2. **Object Relationships (Composition/Aggregation):** Combining distinct abstract entities like `dosen.java` and `matakuliah.java` into a single logical execution transaction via `jadwalMengajarDosen.java`.

### File Structure
- `dosen.java` : The entity class representing a Lecturer, including attributes like Name and Identification Number.
- `matakuliah.java` : The entity class representing an Academic Subject/Course, including Credits (SKS) and Course IDs.
- `jadwalMengajarDosen.java` : The core driver class that bridges Lecturers and Subjects, creating a structured associative output.

### How to Run
Since this is a core Java OOP project without external dependencies (Maven/Gradle), compiling it natively is very straightforward:
```bash
# 1. Compile all java files
javac *.java

# 2. Run the main driver class
java jadwalMengajarDosen
```

---

## 🇮🇩 Bahasa Indonesia

### Tentang Proyek Ini
Proyek ini dikembangkan sebagai pemenuhan Tugas Ujian Tengah Semester (UTS) untuk mata kuliah Struktur Data dan Pemrograman Berorientasi Objek. Program ini adalah sebuah aplikasi konsol berbasis Java yang dirancang untuk memodelkan dan mengelola hubungan akademik inti antara Dosen, Mata Kuliah, dan Jadwal Mengajar mereka.

### Arsitektur & Logika Koding
Kode ini ditulis dengan kepatuhan tinggi terhadap prinsip-prinsip **Pemrograman Berorientasi Objek (OOP)** secara murni. Proyek ini menonjolkan penerapan:
1. **Enkapsulasi (Pembungkusan):** Melindungi aset data krusial objek (seperti NIDN Dosen, Nama Matkul) dan hanya membuka aksesnya lewat metode *getter* dan *setter*.
2. **Relasi Objek (Komposisi/Agregasi):** Menghubungkan entitas yang terpisah seperti `dosen.java` dan `matakuliah.java` menjadi satu kesatuan logika transaksi jadwal di dalam fungsi `jadwalMengajarDosen.java`.

### Struktur File
- `dosen.java` : Kelas entitas (*Blueprint*) yang merepresentasikan wujud fisik Dosen (Atribut berupa Nama, NIDN, dsb).
- `matakuliah.java` : Kelas entitas yang merepresentasikan entitas beban Mata Kuliah universitas (Atribut SKS, Kode Kelas).
- `jadwalMengajarDosen.java` : Kelas penggerak utama (*Main Class*) yang menyatukan relasi Dosen dan Matkul sehingga bisa di-cetak (*Print*) melaui terminal layar.

### Langkah-langkah Menjalankan Program (Terminal / CMD)
Karena ini adalah proyek murni fondasional (*Fundamental*) Java tanpa bantuan *library* tambahan berat, Anda cukup menjalankan kompilasi manual di terminal Anda:
```bash
# 1. Satukan kompilasi semua file java-nya
javac *.java

# 2. Jalankan mesin utamanya
java jadwalMengajarDosen
```
