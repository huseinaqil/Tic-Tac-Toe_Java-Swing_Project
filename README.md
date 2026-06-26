# Game Tic-Tac-Toe Sederhana dengan Java Swing, Login, dan Statistik

ES234211 - Programming Fundamental | Small Project

## Student Information
Name        : Muh. Husein Aqilah
Student ID  : 5026251101
Class       : A

## Project Description
Project ini adalah game Tic-Tac-Toe sederhana yang dibuat menggunakan Java
Swing. Aplikasi ini mengharuskan user login terlebih dahulu sebelum bermain,
mencatat statistik permainan (wins, losses, draws, score) ke dalam satu
tabel database, dan menampilkan Top 5 pemain berdasarkan skor tertinggi.

Pemain selalu menggunakan simbol **X** dan jalan pertama. Komputer
menggunakan simbol **O** dan memilih kotak kosong secara acak untuk
langkahnya.

## Features
- Login menggunakan database (username & password dicek ke tabel `players`)
- Bermain Tic-Tac-Toe lewat GUI Swing (JFrame, JButton, JLabel, JPanel)
- Deteksi menang/kalah/seri, dengan langkah tidak valid (klik kotak yang sudah terisi) diblokir
- Statistik (wins, losses, draws, score) diupdate ke database setiap kali game selesai
- Tampilan statistik pribadi, diambil langsung dari database
- Tampilan Top 5 scorer menggunakan JTable, diambil langsung dari database (tidak ada data hardcode)
- Navigasi sederhana antar window: Login, Main Menu, Game, Statistics, dan Top 5 Scorers

## Scoring System
| Hasil  | Perubahan Skor |
|--------|-----------------|
| Win    | +10 poin        |
| Draw   | +3 poin         |
| Lose   | +0 poin         |

## Database
Database yang digunakan: **PostgreSQL**

Database ini hanya berisi **satu tabel**: `players`

| Kolom    | Tipe          | Keterangan                  |
|----------|---------------|------------------------------|
| id       | SERIAL (PK)   | Id pemain, auto increment   |
| username | VARCHAR(50)   | Username untuk login, unik  |
| password | VARCHAR(100)  | Password untuk login        |
| wins     | INT           | Total kemenangan            |
| losses   | INT           | Total kekalahan              |
| draws    | INT           | Total seri                   |
| score    | INT           | Total skor terakumulasi     |

## Cara Membuat Database
1. Buka PostgreSQL (lewat DBeaver, pgAdmin, atau `psql`).
2. Buat database dengan nama `TicTacToe`.
3. Connect ke database tersebut, lalu jalankan script pembuatan tabel
   dan data contoh di `database/schema.sql`. Script ini akan:
   - Membuat tabel `players`.
   - Memasukkan 5 user contoh (`student1` ... `student5`, password `12345`).

## Cara Menjalankan Program
1. Pastikan Java JDK sudah terinstall (JDK 8 atau lebih baru).
2. Download driver JDBC PostgreSQL (`postgresql-x.x.x.jar`) dan tambahkan
   ke classpath project (di Eclipse: klik kanan project → Build Path →
   Configure Build Path → Libraries → Add External JARs...).
3. Buka `src/DatabaseManager.java` dan pastikan setting koneksinya sesuai
   dengan konfigurasi kamu sendiri:
   ```java
   private static final String URL = "jdbc:postgresql://localhost:5433/TicTacToe";
   private static final String USER = "username_kamu";
   private static final String PASSWORD = "password_kamu";
   ```
4. Jalankan `Main.java` (klik kanan → Run As → Java Application).
5. Login menggunakan salah satu akun contoh, misalnya `student1` / `12345`.

## Penjelasan Class
- **Main** — Memulai program dan membuka `LoginFrame`.
- **DatabaseManager** — Menyimpan konfigurasi koneksi JDBC (URL, user, password) dan mengembalikan objek `Connection`.
- **Player** — Model class yang menyimpan data pemain: id, username, wins, losses, draws, dan score.
- **PlayerService** — Menangani login, mengambil data pemain berdasarkan id, mengupdate statistik setelah game, dan mengambil Top 5 scorer. Semua query SQL ada di class ini.
- **GameBoard** — Model class yang hanya menyimpan data papan 3x3 (9 kotak). Menyediakan method sederhana untuk membaca/menulis satu kotak dan mengecek apakah papan sudah penuh.
- **GameLogic** — Memegang objek `GameBoard` dan menerapkan aturan Tic-Tac-Toe di atasnya: validasi langkah, cek pemenang, cek seri, dan menentukan langkah komputer.
- **LoginFrame** — Window Swing untuk input username dan password.
- **MainMenuFrame** — Window Swing dengan tombol navigasi: Start Game, My Statistics, Top 5 Scorers, Exit.
- **GameFrame** — Window Swing dengan papan 9 tombol; menghubungkan klik pemain ke `GameLogic` dan mengupdate database lewat `PlayerService` setelah game selesai.
- **StatisticsFrame** — Window Swing yang menampilkan wins, losses, draws, dan score pemain yang sedang login (diambil langsung/terbaru dari database).
- **TopScorersFrame** — Window Swing yang menampilkan Top 5 pemain dalam bentuk `JTable`, diambil langsung dari database.

## Screenshot
![alt text](GUI_Screenshot/Login.png)
![alt text](GUI_Screenshot/Main_Menu.png)
![alt text](GUI_Screenshot/Game_Frame.png)
![alt text](GUI_Screenshot/Statistics.png)
![alt text](GUI_Screenshot/Top_5_Scores.png)

## Link GitHub Repository
https://github.com/huseinaqil/Tic-Tac-Toe_Java-Swing_Project

## Link Video
YouTube: https://www.youtube.com/watch?v=bfDS0SaPsZs
