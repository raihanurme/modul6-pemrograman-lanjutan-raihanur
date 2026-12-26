# Modul 6 - Pemrograman Lanjutan

Project ini berisi contoh sederhana untuk mempelajari tiga cara menyusun program Python: prosedural, fungsional, dan berorientasi objek (OOP). Contohnya menggunakan perhitungan luas segitiga dan pengelolaan gaji karyawan.

## Isi project

| File | Materi |
| --- | --- |
| `Prosedural.py` | Menghitung luas segitiga dengan langkah-langkah berurutan di dalam fungsi. |
| `Fungsional.py` | Memisahkan masukan dan perhitungan ke fungsi, lalu mengembalikan hasil dengan `return`. |
| `OOP.py` | Membuat objek segitiga dari class dan menghitung luas melalui method. |
| `ProgramManajemenKaryawan.py` | Membuat objek karyawan dan menghitung gaji dengan bonus berdasarkan performa. |

## Persiapan

Pastikan Python 3 sudah terpasang. Untuk memeriksa instalasi, buka PowerShell atau terminal lalu jalankan:

```powershell
py --version
```

Jalankan perintah-perintah berikut dari folder project ini.

## Menjalankan contoh

```powershell
py Prosedural.py
py Fungsional.py
py OOP.py
py ProgramManajemenKaryawan.py
```

Jalankan satu perintah setiap kali. Beberapa program akan meminta masukan melalui terminal.

### `Prosedural.py`

Program meminta alas dan tinggi segitiga, kemudian menghitung luas dengan rumus:

```text
luas = 0.5 x alas x tinggi
```

Fungsi `hitung_luas()` mengerjakan proses masukan, perhitungan, dan penampilan hasil. Program memanggil fungsi ini dua kali, sehingga masukan diminta dua kali.

### `Fungsional.py`

Program menunjukkan fungsi-fungsi dengan tugas terpisah:

- `input_alas_dan_tinggi()` meminta masukan lalu mengembalikan kedua nilai.
- `hitung_luas(alas, tinggi)` menghitung luas dan mengembalikan hasilnya.

Hasil yang dikembalikan oleh `return` dapat digunakan oleh bagian program lain, misalnya untuk ditampilkan dengan `print()`. Sebelum meminta masukan, program juga menampilkan hasil contoh perhitungan dengan alas 5 dan tinggi 10.

### `OOP.py`

`Segitiga` adalah sebuah **class**, yaitu cetakan untuk membuat objek segitiga. Setiap objek menyimpan alas dan tinggi sendiri, sedangkan method `get_luas()` menghitung luas berdasarkan data objek tersebut. Contoh ini membuat dua objek dengan ukuran berbeda.

### `ProgramManajemenKaryawan.py`

Class `Karyawan` menyimpan nama, jabatan, dan gaji. Method `total_gaji()` mengembalikan gaji pokok, ditambah bonus tahunan sebesar Rp1.000.000 jika performa karyawan baik.

Program akan meminta data dua karyawan dan menanyakan performa masing-masing. Jawab `yes` untuk mendapatkan bonus; jawaban lain dianggap tidak mendapatkan bonus. Gaji dimasukkan sebagai bilangan bulat.

## Istilah penting

- **Fungsi**: kumpulan instruksi untuk melakukan suatu tugas.
- **Parameter**: nilai yang diberikan kepada fungsi atau method.
- **`return`**: mengirimkan hasil dari fungsi agar bisa digunakan kembali.
- **Class**: cetakan yang menjelaskan data dan tindakan yang dimiliki objek.
- **Objek**: sesuatu yang dibuat dari class.
- **Atribut**: data yang disimpan pada objek atau class.
- **Method**: fungsi yang menjadi bagian dari class.
