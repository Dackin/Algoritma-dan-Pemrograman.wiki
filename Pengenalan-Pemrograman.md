# Code Editor

Untuk memulai menulis kode kita harus punya _tools_ dulu nih yaitu code editor

* VScode

Untuk menggunakan bahasa C++ di Vscode kita juga perlu untuk mengsetup Vscode kita dulu nih dengan menginstall extension C++ bisa lihat [tutorial install extension](https://code.visualstudio.com/docs/languages/cpp). Kita juga perlu menginstall compiler gcc [MingW Download](https://sourceforge.net/projects/mingw/).

Setelah mengdownload MingW installer, dapat diikuti prosesnya. Pada saat menu memilih package, pilih base dan gcc-g++. Di atas kiri dari program, buka installation dan pilih Apply Changes, lalu tunggu hingga instalasi selesai.

Untuk verifikasi jika compiler berhasil diinstall, buka terminal lewat Windows + R, isi cmd untuk membuka terminal, lalu jalankan

```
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

```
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
```
#include <iostream>
using namespace std;
```
**Header** adalah bagian paling atas atau awal dari suatu prgoram makanya dinamakan header, jadi pada bagian ini digunakan untuk menambahkan library(fungsi kode yang sudah ada) yang dibutuhkan dalam program kita atau dapat disebut juga **preprocessor**

* `include <iostream` -> memanggil library iostream
* `using namespace std;` -> menghilangkan prefix std:: dalam penulisan kode

### Function
```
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
```
cout << "Hello, World!";
retrun 0;
```
Sepertinya sudah dibahas di awal-awal tadi kalo statement adalah perintah/instruksi apa yang harus kode kita lakukan. semua **Statement** di C++ harus di akhiri dengan `;` 

* `cout << "Hello, WOrld!";` -> mengeprint kalimat bertuliskan **Hello, World!**
* `return 0;` -> keluar dari fungsi main

### Comment
Seperti artinya yaitu komentar adalah tulisan yang tidak akan dieksekusi dalam program, meskipun begitu komentar sangat penting dalam program untuk dapat menambahkan penjelasan dari setiap statement yang kita tulis atau bagaimana cara algoritma kode kita berjalan 

## Variable

### Tipe Data Dasar

### Konstanta dan Literal

## Input dan Output

### Input

### Output

## Operator

### Operator Assignment

### Operator Aritmatika

### Operator Increment dan Decrement

### Operator Relasional dan Logika
