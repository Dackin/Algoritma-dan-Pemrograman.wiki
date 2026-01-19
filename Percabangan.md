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

