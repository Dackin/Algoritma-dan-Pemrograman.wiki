# Code Editor

Untuk memulai menulis kode kita harus punya _tools_ dulu nih yaitu code editor

* VScode

Untuk menggunakan bahasa C++ di Vscode kita juga perlu untuk mengsetup Vscode kita dulu nih dengan menginstall extension C++ bisa lihat [tutorial install extension](https://code.visualstudio.com/docs/languages/cpp). Kita juga perlu menginstall compiler gcc [MingW Download](https://sourceforge.net/projects/mingw/).

Setelah mengdownload MingW installer, dapat diikuti prosesnya. Pada saat menu memilih package, pilih base dan gcc-g++. Di atas kiri dari program, buka installation dan pilih Apply Changes, lalu tunggu hingga instalasi selesai.

Untuk verifikasi jika compiler berhasil diinstall, buka terminal lewat Windows + R, isi cmd untuk membuka terminal, lalu jalankan

```bash
gcc --version
```

Jika mengeluarkan error, maka perlu ditambah alamat directory dari compiler ke dalam PATH komputer kamu. Berikut adalah langkah-langkah untuk memasukkan ke PATH.

* Tekan Windows dan cari Edit environment variables for your account.
* Di dalam User variables, edit variabel Path.
* Pilih New dan tambahkan destinasi directory folder MingW yang sudah kamu install. Jika kamu tidak mengubah directory tujuannya di installer, maka isi C:\MingW\bin. Jika diubah, maka tambahkan \bin setelah directory yang kamu ganti.


# C++

## Statement
Dalam suatu program, **Statement** atau pernyataan adalah instruksi yang memiliki makna tertentu agar suatu program bisa melakukan tindakan yang sesuai perintah

## Program Pertama
Ayo kita coba menulis program terkenal untuk memulai belajar pemrograman

```cpp
#include <iostream>
using namespace std;

int main(){
    cout << "Hello, World!";
    return 0;
}
```

## Struktur Program
Coba kita perhatikan kode di atas, kode itu memiliki bagian-bagian di dalamnya

### Header
```cpp
#include <iostream>
using namespace std;
```
**Header** adalah bagian paling atas atau awal dari suatu prgoram makanya dinamakan header, jadi pada bagian ini digunakan untuk menambahkan library(fungsi kode yang sudah ada) yang dibutuhkan dalam program kita atau dapat disebut juga **preprocessor**

* `include <iostream` -> memanggil library iostream
* `using namespace std;` -> menghilangkan prefix std:: dalam penulisan kode

### Function
```cpp
int main(){
    
}
```
**Function** adalah bagian dimana kode kita akan berjalan di dalam C++. kode pertama akan dijalankan pada fungsi `Main()`. Namun kita juga dapat menambahkan fungsi lain di luar fungsi `main()`

* `int main()` -> nama fungsi
* `{` -> pembuka fungsi
* `}` -> penutup fungsi

### Whitespace
**Whitespace** adalah bagian kosong dalam kode bisa berisi spasi atau barisan kosong yang akan _diskip_ oleh kode.

### Statement
```cpp
cout << "Hello, World!";
retrun 0;
```
Sepertinya sudah dibahas di awal-awal tadi kalo statement adalah perintah/instruksi apa yang harus kode kita lakukan. semua **Statement** di C++ harus di akhiri dengan `;` 

* `cout << "Hello, WOrld!";` -> mengeprint kalimat bertuliskan **Hello, World!**
* `return 0;` -> keluar dari fungsi main

### Comment
Seperti artinya yaitu komentar adalah tulisan yang tidak akan dieksekusi dalam program, meskipun begitu komentar sangat penting dalam program untuk dapat menambahkan penjelasan dari setiap statement yang kita tulis atau bagaimana cara algoritma kode kita berjalan. contoh penulisan komentar:

```cpp
//ini adalah komentar
```

```cpp
/*
ini juga adalah komentar
tapi ini bisa banyak baris
*/
```

## Variable
secara sederhana variable adalah tempat menampung suatu data atau nilai pada memori yang memiliki nilai yang dapat berubah-ubah selama program berjalan. Variable memiliki banyak jenis dan fungsi yang berbeda-beda seperti contohnya tipe data integer dapat menyimpan angka.

Variabel dapat dianalogikan sebagai sebuah gelas. Gelas dalam hal ini disebut sebagai variabel. Pada umumnya, gelas digunakan untuk menampung cairan. Dalam hal ini cairan adalah tipe datanya. Kemudian, contoh dari cairan adalah air, yakni dalam hal ini data yang akan disimpan oleh gelas.

### Tipe Data Dasar
Tipe data memiliki banyak jenis yang dibedakan berdasarkan fungsi penyimpanannya dari menampung angka bulat, angka desimal, dan huruf/simbol.

**Tipe Data Bilangan Bulat**
| Tipe Data | Memory (Byte) | Jangkauan Nilai |
| :--- | :---: | :--- |
| **short** | 2 | -2<sup>15</sup> s.d. 2<sup>15</sup>-1 |
| **unsigned short** | 2 | 0 s.d. 2<sup>16</sup>-1 |
| **int** | 4 | -2<sup>31</sup> s.d. 2<sup>31</sup>-1 |
| **unsigned int** | 4 | 0 s.d. 2<sup>32</sup>-1 |
| **long** | 4 | -2<sup>31</sup> s.d. 2<sup>31</sup>-1 |
| **unsigned long** | 4 | 0 s.d. 2<sup>32</sup>-1 |
| **long long** | 8 | -2<sup>63</sup> s.d. 2<sup>63</sup>-1 |
| **unsigned long long** | 8 | 0 s.d. 2<sup>64</sup>-1 |

**Tipe Data Bilangan Desimal**
| Tipe Data | Memory (Byte) | Presisi (Digit) | Jangkauan Nilai (Approx) |
| :--- | :---: | :---: | :--- |
| **float** | 4 | 7 digit | ±1.18 x 10<sup>-38</sup> s.d. ±3.4 x 10<sup>38</sup> |
| **double** | 8 | 15 digit | ±2.23 x 10<sup>-308</sup> s.d. ±1.8 x 10<sup>308</sup> |
| **long double** | 12 / 16 | 19+ digit | ±3.36 x 10<sup>-4932</sup> s.d. ±1.18 x 10<sup>4932</sup> |

**Tipe Data Karakter atau Teks**
| Tipe Data | Memory (Byte) | Keterangan | Contoh |
| :--- | :---: | :--- | :--- |
| **char** | 1 | Menyimpan 1 karakter (ASCII) | `'A'`, `'z'`, `'1'` |
| **string** | Dinamis | Kumpulan karakter (teks) | `"Halo Dunia"` |
| **bool** | 1 | Logika Benar/Salah | `true`, `false` |

### Identifier
adalah Nama dari suatu variable, fungsi, structure, dan lain-lain. untuk cara menulis memiliki aturan:

Aturan penamaan identifier:

* Identifier tidak boleh mempunyai 2 nama yang sama seperti 2 variable namanya sama maupun dengan nama fungsi
* Identifier bukan merupakan [keyword](https://en.cppreference.com/w/cpp/keywords.html).
* Identifier hanya boleh terdiri dari huruf lowercase, huruf uppercase, digit, dan simbol underscore ( _ ).
* Identifier tidak boleh mengandung whitespace.
* Identifier harus dimulai dengan huruf atau simbol underscore. Tidak boleh dimulai dengan digit/angka.
* Bersifat case-sensitive, artinya identifier variable berbeda dengan vAriaBle.

### Penulisan Variable
**Cara mendeklarasikan variable adalah**
```
<tipe_data> <identifier>;
```

Contoh:
```cpp
int x;
```

**untuk menulis lebih dari satu variable**
```
<tipe_data> <identifier1>, <identifier2> <dst..>;
```

contoh:
```cpp
int x, y;
```
**Kita juga dapat menginisialisasi nilai variable pada awal deklarasi**
```
<tipe_data> <identifier> = <nilai_awal>;
```

contoh:
```cpp
int x = 10;
```

**untuk mengubah atau mengisi suatu nilai dapat ditulis**
```
<tipe_data> <identifier>;
<identifier> = nilai;
```

contoh:
```cpp
int x;
x = 10;
```

### Konstanta dan Literal
Istilah konstanta merujuk pada suatu nilai tetap, tidak dapat berubah/diubah bahkan oleh program itu sendiri. Literal adalah konstanta yang nilainya kita tulis secara eksplisit pada kode.

Coba lihat kode ini:
```cpp
int nilai_max = 100;
float PI = 3.14;
float g = 9.8;
```

kode di atasbukan merupakan konstanta karena nilainya dapat kita ubah-ubah, ada cara untuk dapat menuliskan nilai konstan yaitu:

```cpp
const int nilai_max = 100;
const float PI = 3.14;
const float g = 9.8;
```
Kita dapat menuliskan suatu nilai konstan ke dalam sebuah variable dengan menambahkan keyword const yang berarti konstan dimana nilai dari variable ini tidak dapat diubah oleh program.

bagaimana jika kita coba ubah di dalam program?
```cpp
const int nilai max = 100;
nilai max = 90; //error
```
jika kita mecoba untuk merubah suatu variable constant di dalam program maka program akan error.

## Input dan Output
Tentu kita tidak mau program kita selalu harus kita ubah penulisan kodenya saat kita ingin mengganti suatu nilai. Maka dari itu kita dapat membuatnya interaktif dengan menambahkan fungsi input dalam program kita. Disini kita akan menggunakan fungsi input bawaan library iostream jadi kita harus menambahkannya pada header kita untuk menggunakannya.

### Input
Coba kita perhatikan kode ini:
```cpp
#include <iostream>
using namespace std;

int main(){
    int x;
    cin >> x;
    return 0;
}
```

jika kita lihat ada keyword baru yang ditulis pada kode di atas yaitu `cin >> x;` simpelnya `cin` adalah keyword pemanggil fungsi input untuk mengisi nilai dari variable x. Lalu `>>` itu apa? itu emang harus dari yang buat mau ada simbol `>>` nya yaudah tulis aja.

### Output
Coba kita perhatikan kode ini:
```cpp
#include <iostream>
using namespace std;

int main(){
    int x;
    cin >> x;
    
    cout << "Nilai x adalah " << x;
    
    return 0;
}
```

okeh sekarang ada line baru `cout << "Nilai x adalah " << x;` dan disini ada `cout` yaitu fungsi untuk output dan `<<` adalah bagian dari penulisan fungsinya juga.

## Operator
adalah cara mengoperasikan suatu nilai maupun kondisi dalam suatu program.

### Operator Assignment
operator ini sudah kita gunakan dari tadi tau, ya itu adalah `=` dan hanya `=` yang dapat menjadi operator assignment 

### Operator Aritmatika
| Simbol | Keterangan | Contoh Penggunaan |
| :---: | :--- | :--- |
| `+` | Penjumlahan | `10 + 5 = 15` |
| `-` | Pengurangan | `10 - 5 = 5` |
| `*` | Perkalian | `10 * 5 = 50` |
| `/` | Pembagian | `10 / 2 = 5` |
| `%` | Sisa Bagi (Modulus) | `10 % 3 = 1` |

### Operator Increment dan Decrement
| Simbol | Keterangan | Ekuivalen Dengan |
| :---: | :--- | :--- |
| `++` | Increment (Tambah 1) | `a = a + 1` |
| `--` | Decrement (Kurang 1) | `a = a - 1` |
| `+=` | Tambah lalu simpan | `a += 5` → `a = a + 5` |
| `-=` | Kurang lalu simpan | `a -= 5` → `a = a - 5` |
| `*=` | Kali lalu simpan | `a *= 2` → `a = a * 2` |
| `/=` | Bagi lalu simpan | `a /= 2` → `a = a / 2` |

### Operator Relasional dan Logika
| Simbol | Keterangan | Contoh (Jika a=5, b=3) |
| :---: | :--- | :--- |
| `==` | Sama dengan | `a == b` (False) |
| `!=` | Tidak sama dengan | `a != b` (True) |
| `>` | Lebih besar dari | `a > b` (True) |
| `<` | Lebih kecil dari | `a < b` (False) |
| `>=` | Lebih besar atau sama dengan | `a >= 5` (True) |
| `<=` | Lebih kecil atau sama dengan | `a <= 5` (True) |

| Simbol | Keterangan | Contoh Logika |
| :---: | :--- | :--- |
| `&&` | **AND** (Dan) - Keduanya harus benar | `true && false` → **False** |
| `\|\|` | **OR** (Atau) - Salah satu benar cukup | `true \|\| false` → **True** |
| `!` | **NOT** (Pembalik) - Membalik nilai | `!true` → **False** |