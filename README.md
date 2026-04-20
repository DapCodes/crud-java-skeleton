# Java CRUD + MySQL — Starter Project

Project belajar CRUD (Create, Read, Update, Delete) menggunakan Java murni + MySQL via XAMPP.
Tidak pakai framework — supaya paham fondasi sebelum pakai Spring Boot dll.

---

## Struktur Folder

```
project/
├── src/
│   ├── config/
│   │   └── DBConnection.java       ← koneksi ke MySQL (JDBC)
│   ├── model/
│   │   └── Mahasiswa.java          ← representasi tabel db (POJO)
│   ├── repository/
│   │   └── MahasiswaRepository.java ← semua query SQL
│   ├── service/
│   │   └── MahasiswaService.java   ← logika bisnis
│   └── Main.java                   ← entry point program
├── lib/
│   └── mysql-connector-j.jar       ← driver MySQL (download manual)
├── out/                            ← hasil compile (.class files)
└── README.md
```

### Penjelasan tiap folder

| Folder | Fungsi | Analogi |
|---|---|---|
| `config/` | Satu class khusus buka/tutup koneksi DB | Kunci pintu gudang |
| `model/` | Class yang merepresentasikan 1 baris tabel | Formulir data |
| `repository/` | Semua kode SQL ada di sini, tidak boleh ada SQL di tempat lain | Kasir yang akses stok |
| `service/` | Logika bisnis — validasi, kalkulasi sebelum simpan ke DB | Manajer yang atur kasir |
| `Main.java` | Entry point — yang pertama dijalankan Java | Pintu masuk gedung |
| `lib/` | File `.jar` eksternal (driver, library) | Alat tambahan |
| `out/` | Hasil compile otomatis, jangan diedit manual | Hasil cetakan |

---

## Persiapan

### 1. Install yang dibutuhkan
- [JDK 17+](https://adoptium.net/) — Java Development Kit
- [XAMPP](https://www.apachefriends.org/) — untuk MySQL lokal
- [MySQL Connector/J](https://dev.mysql.com/downloads/connector/j/) — download file `.jar`, pilih "Platform Independent"

### 2. Taruh driver MySQL
Setelah download, copy file `mysql-connector-j-x.x.x.jar` ke folder `lib/`:
```
lib/
└── mysql-connector-j-9.x.x.jar
```

### 3. Jalankan XAMPP
- Buka XAMPP Control Panel
- Start **Apache** dan **MySQL**
- Buka browser → `http://localhost/phpmyadmin`

### 4. Buat database dan tabel
Di phpMyAdmin, jalankan SQL ini:
```sql
CREATE DATABASE db_mahasiswa;

USE db_mahasiswa;

CREATE TABLE mahasiswa (
    id    INT PRIMARY KEY AUTO_INCREMENT,
    nama  VARCHAR(100) NOT NULL,
    npm   VARCHAR(20)  NOT NULL UNIQUE,
    umur  INT,
    jurusan VARCHAR(50)
);
```

---

## Urutan Mengisi Kode

Isi file dalam urutan ini supaya tidak bingung dependency-nya:

```
1. model/Mahasiswa.java          ← tidak butuh class lain
2. config/DBConnection.java      ← tidak butuh class lain
3. repository/MahasiswaRepository.java  ← butuh Model + DBConnection
4. service/MahasiswaService.java ← butuh Repository
5. Main.java                     ← butuh semua di atas
```

---

## Cara Compile dan Jalankan (Terminal)

### Compile
```bash
# Dari folder root project
javac -cp lib/mysql-connector-j-9.x.x.jar -d out \
  src/config/DBConnection.java \
  src/model/Mahasiswa.java \
  src/repository/MahasiswaRepository.java \
  src/service/MahasiswaService.java \
  src/Main.java
```

### Jalankan
```bash
# Mac / Linux
java -cp "out:lib/mysql-connector-j-9.x.x.jar" Main

# Windows
java -cp "out;lib/mysql-connector-j-9.x.x.jar" Main
```

> Sesuaikan nama file `.jar` dengan versi yang kamu download.

---

## Konsep yang Perlu Dipahami Sebelum Mulai

### JDBC — Jembatan Java ke MySQL
```
Java Code
   ↓
JDBC API  (java.sql.*)
   ↓
MySQL Connector/J  (file .jar di lib/)
   ↓
MySQL Server  (XAMPP)
```

### 4 class penting di JDBC

| Class | Fungsi |
|---|---|
| `DriverManager.getConnection()` | Buka koneksi ke DB |
| `Connection` | Objek koneksi yang aktif |
| `PreparedStatement` | Jalankan query dengan parameter aman |
| `ResultSet` | Tampung hasil query SELECT |

### Kenapa pakai PreparedStatement, bukan Statement biasa?
```java
// BERBAHAYA — rentan SQL Injection
String query = "SELECT * FROM mahasiswa WHERE nama = '" + input + "'";

// AMAN — pakai PreparedStatement
String query = "SELECT * FROM mahasiswa WHERE nama = ?";
PreparedStatement ps = conn.prepareStatement(query);
ps.setString(1, input);
```

---

## Template Kode Dasar

### DBConnection.java
```java
package config;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class DBConnection {
    private static final String URL  = "jdbc:mysql://localhost:3306/db_mahasiswa";
    private static final String USER = "root";
    private static final String PASS = "";  // default XAMPP kosong

    public static Connection getConnection() throws SQLException {
        return DriverManager.getConnection(URL, USER, PASS);
    }
}
```

### model/Mahasiswa.java (POJO)
```java
package model;

public class Mahasiswa {
    private int id;
    private String nama;
    private String npm;
    private int umur;
    private String jurusan;

    // Constructor kosong
    public Mahasiswa() {}

    // Constructor lengkap
    public Mahasiswa(String nama, String npm, int umur, String jurusan) {
        this.nama    = nama;
        this.npm     = npm;
        this.umur    = umur;
        this.jurusan = jurusan;
    }

    // Getter & Setter
    public int    getId()      { return id; }
    public void   setId(int id){ this.id = id; }

    public String getNama()         { return nama; }
    public void   setNama(String n) { this.nama = n; }

    public String getNpm()          { return npm; }
    public void   setNpm(String n)  { this.npm = n; }

    public int    getUmur()         { return umur; }
    public void   setUmur(int u)    { this.umur = u; }

    public String getJurusan()          { return jurusan; }
    public void   setJurusan(String j)  { this.jurusan = j; }

    @Override
    public String toString() {
        return "[" + id + "] " + nama + " | " + npm + " | " + jurusan;
    }
}
```

### repository/MahasiswaRepository.java
```java
package repository;

import config.DBConnection;
import model.Mahasiswa;

import java.sql.*;
import java.util.ArrayList;
import java.util.List;

public class MahasiswaRepository {

    // CREATE
    public void tambah(Mahasiswa m) throws SQLException {
        String sql = "INSERT INTO mahasiswa (nama, npm, umur, jurusan) VALUES (?, ?, ?, ?)";
        try (Connection conn = DBConnection.getConnection();
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setString(1, m.getNama());
            ps.setString(2, m.getNpm());
            ps.setInt(3,    m.getUmur());
            ps.setString(4, m.getJurusan());
            ps.executeUpdate();
        }
    }

    // READ ALL
    public List<Mahasiswa> getAll() throws SQLException {
        List<Mahasiswa> list = new ArrayList<>();
        String sql = "SELECT * FROM mahasiswa";
        try (Connection conn = DBConnection.getConnection();
             Statement st = conn.createStatement();
             ResultSet rs = st.executeQuery(sql)) {
            while (rs.next()) {
                Mahasiswa m = new Mahasiswa();
                m.setId(rs.getInt("id"));
                m.setNama(rs.getString("nama"));
                m.setNpm(rs.getString("npm"));
                m.setUmur(rs.getInt("umur"));
                m.setJurusan(rs.getString("jurusan"));
                list.add(m);
            }
        }
        return list;
    }

    // UPDATE
    public void update(Mahasiswa m) throws SQLException {
        String sql = "UPDATE mahasiswa SET nama=?, umur=?, jurusan=? WHERE id=?";
        try (Connection conn = DBConnection.getConnection();
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setString(1, m.getNama());
            ps.setInt(2,    m.getUmur());
            ps.setString(3, m.getJurusan());
            ps.setInt(4,    m.getId());
            ps.executeUpdate();
        }
    }

    // DELETE
    public void hapus(int id) throws SQLException {
        String sql = "DELETE FROM mahasiswa WHERE id = ?";
        try (Connection conn = DBConnection.getConnection();
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setInt(1, id);
            ps.executeUpdate();
        }
    }
}
```

### service/MahasiswaService.java
```java
package service;

import model.Mahasiswa;
import repository.MahasiswaRepository;

import java.sql.SQLException;
import java.util.List;

public class MahasiswaService {

    private MahasiswaRepository repo = new MahasiswaRepository();

    public void tambahMahasiswa(String nama, String npm, int umur, String jurusan) throws SQLException {
        // Validasi sederhana sebelum ke DB
        if (nama == null || nama.isEmpty()) throw new IllegalArgumentException("Nama tidak boleh kosong");
        if (umur <= 0 || umur > 99)        throw new IllegalArgumentException("Umur tidak valid");

        Mahasiswa m = new Mahasiswa(nama, npm, umur, jurusan);
        repo.tambah(m);
        System.out.println("Mahasiswa berhasil ditambahkan.");
    }

    public void tampilSemua() throws SQLException {
        List<Mahasiswa> list = repo.getAll();
        if (list.isEmpty()) {
            System.out.println("Belum ada data.");
            return;
        }
        list.forEach(System.out::println);
    }

    public void updateMahasiswa(int id, String nama, int umur, String jurusan) throws SQLException {
        Mahasiswa m = new Mahasiswa();
        m.setId(id);
        m.setNama(nama);
        m.setUmur(umur);
        m.setJurusan(jurusan);
        repo.update(m);
        System.out.println("Data berhasil diupdate.");
    }

    public void hapusMahasiswa(int id) throws SQLException {
        repo.hapus(id);
        System.out.println("Data berhasil dihapus.");
    }
}
```

### Main.java
```java
import service.MahasiswaService;

public class Main {
    public static void main(String[] args) {
        MahasiswaService service = new MahasiswaService();

        try {
            // CREATE
            service.tambahMahasiswa("Budi Santoso", "2024001", 20, "Informatika");
            service.tambahMahasiswa("Siti Rahayu",  "2024002", 21, "Sistem Informasi");

            // READ
            System.out.println("\n=== Daftar Mahasiswa ===");
            service.tampilSemua();

            // UPDATE
            service.updateMahasiswa(1, "Budi Santoso Updated", 21, "Informatika");

            // DELETE
            service.hapusMahasiswa(2);

            // READ lagi
            System.out.println("\n=== Setelah perubahan ===");
            service.tampilSemua();

        } catch (Exception e) {
            System.out.println("Error: " + e.getMessage());
            e.printStackTrace();
        }
    }
}
```

---

## Error Umum dan Solusinya

| Error | Penyebab | Solusi |
|---|---|---|
| `Communications link failure` | MySQL tidak nyala | Start MySQL di XAMPP |
| `Access denied for user 'root'` | Password salah | Cek password di DBConnection, default XAMPP kosong `""` |
| `Unknown database 'db_mahasiswa'` | DB belum dibuat | Jalankan `CREATE DATABASE` di phpMyAdmin |
| `ClassNotFoundException: com.mysql.cj.jdbc.Driver` | File `.jar` tidak ditemukan | Pastikan nama `.jar` di command compile sudah benar |
| `Table doesn't exist` | Tabel belum dibuat | Jalankan `CREATE TABLE` di phpMyAdmin |

---

## Langkah Belajar Selanjutnya

Setelah CRUD ini jalan, kamu bisa lanjut ke:

1. **Input dari user** — pakai `Scanner` supaya data bisa diinput dari terminal
2. **Cari data by ID / nama** — tambah method `getById()` di Repository
3. **Multiple tabel** — relasi antara tabel (JOIN)
4. **GUI sederhana** — pakai Java Swing
5. **Maven / Gradle** — build tool supaya tidak perlu compile manual
6. **Spring Boot** — framework yang pakai semua konsep ini di level produksi