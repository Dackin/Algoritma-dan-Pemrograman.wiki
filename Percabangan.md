# Percabangan

Percabangan memungkinkan kita untuk menentukan kode manakah yang akan kita eksekusi berdasarkan suatu kondisi. Percabangan di bahasa C ada 4, yaitu `if`, `if-else`, `if-else if`, dan `switch`.

## If

```cpp
if (<Ekspresi/Kondisi>) {

    // Kode yang akan dieksekusi jika kondisi tersebut benar

}
```

Cara kerja percabangan if yaitu memeriksa dan mengevaluasi suatu kondisi untuk menentukan apakah instruksi selanjutnya dalam bracket akan dijalankan atau tidak oleh program.

Jika kondisi tersebut bernilai **TRUE (1)**, kode yang di dalam bracket akan dieksekusi.

Sebaliknya jika kondisi tersebut bernilai **FALSE (0)**, kode yang di dalam bracket tidak akan dieksekusi.

Contoh:
Kita ingin membuat program tentang lampu yang otomatis menyala saat jam 7 malam.

```cpp
#include <iostream>
using namespace std;

int main(){
    int jam = 19;
    if (jam >= 19){
        cout << "lampu menyala";
    }
}
```
Output
```
lampu menyala
```

## If - Else
```cpp
if (<Ekspresi/Kondisi>) {

    // Kode yang akan dieksekusi jika kondisi tersebut benar

} else {

    // Kode yang akan dieksekusi jika kondisi tersebut salah

}
```

Cara kerja percabangan if-else yaitu memeriksa kondisi dalam if.
Jika kondisi tersebut bernilai **TRUE (1)**, Program akan menjalankan kode di dalam bracket if.

Sebaliknya jika kondisi tersebut bernilai **FALSE (0)**, kode di bawah else lah yang akan dijalankan.

## If - Else - If
```cpp
if (<Ekspresi/Kondisi>) {

    // Kode yang akan dieksekusi jika kondisi tersebut benar

}else if (<Ekspresi/Kondisi>) {

    // Kode yang akan dieksekusi jika kondisi tersebut salah

}
// Boleh menambahkan else{} apabila perlu
```

Cara kerja percabangan if-else yaitu memeriksa kondisi dalam if.
Jika kondisi tersebut bernilai **TRUE (1)**, Program akan menjalankan kode di dalam bracket if.

Apabila kondisi pertama tidak memenuhi, maka ia akan memerika kondisi didalam else-if, apabila bernilai **TRUE (1)**, maka ia akan menjalankan perintah dalam bracket tersebut, apabila tidak maka ia akan menjalankan sequence selanjutnya.

Apabila kita menyediakan statement else diakhir, maka ketika seluruh kondisi if dan else-if tidak memenuhi atau **FALSE (0)**, maka secara otomatis ia akan menjalankan perintah di dalam else tersebut.

## Switch Case
Selain penggunaan statement if untuk memilih diantara banyak alternatif, terdapat pula statement switch yang memiliki fungsi yang sama, untuk memilih diantara banyak alternatif berdasarkan sebuah kondisi. Kondisi pada statemen switch berisi ekspresi yang dapat menggunakan sebuah variable tunggal bertipe int atau char yang akan diperiksa nilainya di setiap blok case.

Sintaks untuk Switch-Case:
```cpp
switch(ekspresi) {

    case ekspresi-konstan:
        statement;
        break;

    case ekspresi-konstan:
        statement;
        break;
  
    /* Anda bisa memiliki jumlah case sebanyak mungkin */

    /* Anda harus mengakhiri blok kode Switch-Case dengan "default",
       yaitu bagian kode yang akan dieksekusi jika tidak ada case yang memenuhi */

    default: 
        statement;
}
```
Setiap blok, case harus ditambahkan statement break, karena apabila tidak maka ia akan tetap menjalankan blok case di bawahnya hingga bertemu break lain atau pada akhir blok switch.

contoh:
```cpp
#include <iostream>
using namesepace std;

int main()
{
    char platNomor;
    cout << ("Masukkan huruf awal plat nomor anda: ");
    cin >> platNomor;

    switch(platNomor)
    {
        case 'L':
            cout << "Surabaya";
            break;

        case 'B':
            cout << "Jakarta";
            break;

        case 'D':
            cout << "Bandung";
            break;

        case 'N':
            cout << "Malang";
            break;

        default:
            cout << "Karakter plat nomor tidak diketahui";
    } 
    return 0;
}
```

Dalam contoh di atas, ekspresi yang digunakan adalah PlatNomor, di mana case-case nya adalah, huruf plat nomor tersebut, L, B, D, N, dan sebagainya.

## Operator Kondisional
Operator kondisional mempunyai bentuk sintaks sebagai berikut:
```
(ekspresi/kondisi) ? (ekspresi jika TRUE) : (ekspresi jika FALSE);
```
Operator kondisional adalah satu-satunya operator ternary dalam bahasa C. Operator kondisional bertingkah seperti layaknya percabangan if - else. Ekspresi/kondisi yang akan dievaluasi diletakkan sebelum tanda tanya (?). Apabila menghasilkan TRUE, maka program akan mengeksekusi bagian di kiri tanda titik dua. Jika FALSE, akan mengeksekusi bagian di kanan tanda titik dua.

contoh:
```cpp
#include <iostream>
using namespace std;

int main()
{
    int nilai;
    
    cin >> nilai;
    cout << (nilai >= 75 ? "Lulus\n" : "Tidak Lulus\n");
    return 0;
}
```
