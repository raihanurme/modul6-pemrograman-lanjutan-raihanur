# Modul 6 - Pemrograman Lanjutan

## Tentang modul ini

Project ini berisi contoh Python untuk mempelajari beberapa cara menyusun program: **prosedural**, **fungsional**, dan **berorientasi objek (OOP)**. Dua contoh pertama memakai masalah yang sama, yaitu menghitung luas segitiga, supaya cara menyusun kodenya mudah dibandingkan. Contoh terakhir menerapkan OOP untuk menghitung gaji karyawan.

Modul ini cocok untuk pemula yang sudah mengenal dasar Python seperti variabel, fungsi, input, dan output.

## Tujuan belajar

Setelah mencoba program-program di sini, kamu diharapkan dapat:

1. Memahami bahwa satu masalah dapat diselesaikan dengan susunan program yang berbeda.
2. Membuat dan memanggil fungsi.
3. Membedakan fungsi yang mencetak hasil dengan fungsi yang mengembalikan hasil menggunakan `return`.
4. Mengenali class, objek, atribut, dan method.
5. Menggunakan objek untuk menyimpan data dan menjalankan tindakan yang berkaitan.

## Daftar berkas

| Berkas | Isi |
| --- | --- |
| [`Prosedural.py`](Prosedural.py) | Menghitung luas segitiga dengan langkah-langkah di dalam sebuah fungsi. |
| [`Fungsional.py`](Fungsional.py) | Memisahkan fungsi untuk meminta masukan dan fungsi untuk menghitung luas. |
| [`OOP.py`](OOP.py) | Membuat objek `Segitiga` yang menyimpan ukuran dan dapat menghitung luasnya sendiri. |
| [`ProgramManajemenKaryawan.py`](ProgramManajemenKaryawan.py) | Membuat objek `Karyawan` dan menghitung gaji berdasarkan performa. |

## Persiapan

Kamu memerlukan **Python 3**. Tidak ada pustaka tambahan yang perlu dipasang untuk menjalankan contoh-contoh ini.

1. Buka folder project di VS Code, atau buka PowerShell.
2. Jika menggunakan PowerShell, pindah ke folder project dengan perintah berikut:

   ```powershell
   cd "D:\Pemrograman Dasar Lanjutan\Modul6_Raihanur"
   ```

3. Periksa apakah Python sudah tersedia:

   ```powershell
   py --version
   ```

   Jika perintah `py` tidak ditemukan, coba `python --version`.

## Menjalankan program

Di VS Code, buka menu **Terminal > New Terminal**. Pastikan terminal berada di folder project, lalu jalankan **satu** perintah berikut:

```powershell
py Prosedural.py
```

Ganti nama berkasnya untuk mencoba contoh lain:

```powershell
py Fungsional.py
py OOP.py
py ProgramManajemenKaryawan.py
```

Contoh yang meminta data akan menunggu sampai kamu mengetik jawaban di terminal. Tekan **Enter** setelah setiap jawaban.

## 1. Prosedural: langkah-langkah berurutan

Buka [`Prosedural.py`](Prosedural.py). Program membungkus beberapa instruksi ke dalam fungsi `hitung_luas()`. Saat fungsi dipanggil, program:

1. Meminta nilai alas.
2. Meminta nilai tinggi.
3. Menghitung luas.
4. Menampilkan hasil.

Rumus luas segitiga yang digunakan adalah:

```text
luas = 0.5 x alas x tinggi
```

Contoh percobaan:

```text
Masukkan alas: 5
Masukkan tinggi: 10
Luas = 25.0
```

Di bagian akhir berkas, `hitung_luas()` dipanggil dua kali. Artinya, program akan meminta alas dan tinggi **dua kali**. Nilai yang dimasukkan pada pemanggilan pertama tidak otomatis dipakai pada pemanggilan kedua.

Pada contoh ini, fungsi langsung mencetak hasil. Hasilnya terlihat di terminal, tetapi fungsi tidak mengirimkan nilai luas kembali untuk dipakai oleh kode lain.

## 2. Fungsional: fungsi mengembalikan hasil

Buka [`Fungsional.py`](Fungsional.py). Pekerjaan dibagi menjadi dua fungsi agar setiap fungsi punya tugas yang lebih khusus:

- `input_alas_dan_tinggi()` meminta alas dan tinggi, lalu mengembalikan keduanya.
- `hitung_luas(alas, tinggi)` menghitung luas dan mengembalikan hasilnya.

Perhatikan kata `return`. Fungsi yang menggunakan `return` memberikan hasilnya kembali kepada pemanggil. Hasil tersebut dapat disimpan, dicetak, atau dipakai untuk proses lain.

Misalnya, program menghitung contoh tetap terlebih dahulu:

```python
print(hitung_luas(5, 10))
```

Fungsi `hitung_luas()` mengembalikan `25.0`, lalu `print()` menampilkannya. Sesudah itu, program meminta masukan pengguna dan menghitung lagi berdasarkan nilai tersebut.

> Contoh ini memperlihatkan pemakaian fungsi dan `return` yang terpisah. Ini pengenalan sederhana terhadap gaya fungsional, bukan contoh seluruh aturan pemrograman fungsional.

## 3. OOP: class dan objek segitiga

Buka [`OOP.py`](OOP.py). Dalam OOP, data dan tindakan yang berkaitan dapat dikelompokkan di dalam sebuah **class**.

### Class `Segitiga`

`Segitiga` adalah class atau cetakan. Class ini memiliki:

- Atribut `alas` dan `tinggi` untuk menyimpan ukuran segitiga.
- Method `get_luas()` untuk menghitung luas dari ukuran yang tersimpan.

Method khusus `__init__()` dijalankan ketika objek baru dibuat. Contohnya:

```python
segitiga1 = Segitiga(5, 10)
```

Baris tersebut membuat objek bernama `segitiga1`. Nilai `5` dan `10` diberikan ke `__init__()` untuk disimpan sebagai alas dan tinggi.

Kata `self` mengacu pada objek yang sedang bekerja. Jadi, `self.alas` berarti atribut `alas` milik objek itu sendiri. Method dipanggil menggunakan titik:

```python
segitiga1.get_luas()
```

Berkas ini membuat dua objek. `segitiga1` memiliki alas 5 dan tinggi 10 sehingga luasnya `25.0`; `segitiga2` memiliki alas 10 dan tinggi 10 sehingga luasnya `50.0`. Data kedua objek tidak bercampur.

## 4. Studi kasus OOP: manajemen karyawan

Buka [`ProgramManajemenKaryawan.py`](ProgramManajemenKaryawan.py). Contoh ini memakai class `Karyawan` untuk menyimpan dan menghitung informasi karyawan.

### Data karyawan

Setiap objek karyawan memiliki atribut instance berikut:

- `nama`
- `jabatan`
- `gaji`

Objek dibuat melalui `Karyawan(nama, jabatan, gaji)`. Fungsi `buat_karyawan()` meminta data dari pengguna, lalu mengembalikan objek `Karyawan` yang sudah dibuat.

Class juga memiliki atribut `bonus_tahunan` dengan nilai `1000000`. Karena atribut ini ditulis pada tingkat class, bonus tersebut menjadi nilai bersama yang digunakan oleh semua objek karyawan.

### Menghitung total gaji

Method `total_gaji(performa_baik)` menerima nilai benar atau salah:

- Jika `performa_baik` bernilai benar, hasilnya adalah gaji pokok ditambah bonus Rp1.000.000.
- Jika nilainya salah, hasilnya hanya gaji pokok.

Program mengubah jawaban performa menjadi nilai benar/salah dengan membandingkannya dengan teks `yes`. Pemanggilan `.lower()` membuat jawaban seperti `YES` atau `Yes` juga dikenali. Jawaban lain dianggap bukan `yes`, sehingga bonus tidak ditambahkan.

Contoh:

```text
Masukkan nama karyawan: Andi
Masukkan jabatan karyawan: Staf
Masukkan gaji karyawan: 5000000
Masukkan nama karyawan: Siti
Masukkan jabatan karyawan: Staf
Masukkan gaji karyawan: 6000000
Apakah Andi memiliki performa baik? (yes/no): yes
Apakah Siti memiliki performa baik? (yes/no): no
Andi - Total Gaji: 6000000
Siti - Total Gaji: 6000000
```

Pada contoh itu, Andi mendapat bonus sehingga totalnya menjadi 6.000.000. Siti tidak mendapat bonus dan totalnya tetap 6.000.000.

## Membandingkan tiga pendekatan

| Pendekatan | Cara berpikir | Contoh dalam project |
| --- | --- | --- |
| Prosedural | Susun instruksi sebagai urutan langkah untuk menyelesaikan tugas. | Minta ukuran, hitung luas, lalu cetak hasil. |
| Fungsional | Pecah pekerjaan menjadi fungsi yang menerima masukan dan dapat mengembalikan hasil. | Satu fungsi meminta ukuran, fungsi lain menghitung luas. |
| OOP | Kelompokkan data dan tindakan yang berkaitan ke dalam objek. | Objek segitiga menyimpan ukuran dan memiliki method hitung luas. |

Ketiganya bukan berarti satu selalu benar dan yang lain salah. Untuk tugas kecil, langkah prosedural mungkin sudah cukup. Saat program bertambah besar atau banyak data serupa perlu dikelola, fungsi dan objek dapat membantu membuat susunan kode lebih jelas.

## Istilah penting

- **Fungsi**: sekumpulan instruksi yang diberi nama dan dapat dipanggil untuk melakukan tugas.
- **Argumen**: nilai yang dikirim saat memanggil fungsi, misalnya `5` dan `10` pada `hitung_luas(5, 10)`.
- **Parameter**: nama tempat untuk menerima argumen, misalnya `alas` dan `tinggi` pada definisi fungsi.
- **`return`**: mengirimkan hasil dari fungsi kembali kepada bagian program yang memanggilnya.
- **`print()`**: menampilkan teks atau nilai ke terminal; berbeda dari `return`.
- **Class**: cetakan untuk membuat objek yang sejenis.
- **Objek**: data nyata yang dibuat berdasarkan sebuah class.
- **Atribut**: data yang melekat pada objek atau class.
- **Method**: fungsi yang didefinisikan di dalam class dan biasanya bekerja dengan data objek.
- **Atribut instance**: atribut yang nilainya dapat berbeda pada setiap objek, seperti nama karyawan.
- **Atribut class**: atribut yang ditulis pada class dan dapat digunakan bersama, seperti bonus tahunan pada contoh ini.
- **Boolean**: nilai logika `True` atau `False`, misalnya penanda apakah performa karyawan baik.

## Kesalahan umum saat mencoba

- **`py` atau `python` tidak dikenali**: Python mungkin belum terpasang atau belum ditambahkan ke PATH. Coba periksa instalasi Python.
- **Berkas tidak ditemukan**: pastikan terminal sedang berada di folder project sebelum menjalankan perintah.
- **Input ukuran bukan angka**: alas dan tinggi harus berupa angka, misalnya `5`, `10`, atau `2.5`. Teks seperti `lima` tidak dapat diubah menjadi `float`.
- **Input gaji bukan bilangan bulat**: program karyawan menggunakan `int()`, jadi masukkan angka seperti `5000000`, tanpa titik atau koma.
- **Bonus tidak muncul**: masukkan `yes` saat ditanya performa. Jawaban lain dihitung sebagai tidak mendapat bonus.

Contoh-contoh ini dibuat untuk latihan konsep dasar. Program belum memeriksa apakah ukuran segitiga bernilai positif dan belum menangani masukan yang bukan angka; hal tersebut dapat dijadikan latihan pengembangan.

## Latihan mandiri

1. Ubah nilai alas dan tinggi pada `OOP.py`, lalu perkirakan luas sebelum menjalankan program.
2. Tambahkan method pada class `Segitiga` untuk menampilkan nilai alas dan tinggi.
3. Ubah nilai `bonus_tahunan`, lalu uji dengan karyawan yang performanya baik dan tidak baik.
4. Tambahkan karyawan ketiga dengan memanggil `buat_karyawan()` lagi dan hitung performanya.
5. Coba pisahkan proses menghitung luas dan menampilkan hasil pada contoh prosedural.

Kerjakan latihan satu per satu, lalu jalankan lagi program untuk membandingkan hasilnya.
