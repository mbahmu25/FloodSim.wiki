Dalam file main.c merupakan program utama dalam simulasi ini.
beberapa variable penting antara lain
```
float gsd = 0.5; # Nilai GSD dari citra 
int iter = 20; # Jumlah iterasi per-waktu
int hours = 30; # ini aslinya jumlah simulasi dilakukan
```
Karena hujan dalam 1 jam tidak langsung turun semua jadi perlu dilakukan pembagian <br>
dimana hujan ajan dibagi kedalam rentang waktu dalam variable tersebut adalah ```hours``` <br>
Curah hujan akan dibagi dengan jumlah simulasi tersebut, contoh : <br>
```
curah_hujan = 50 # mm 
tinggi_air_tambahan = 50/30 # mm
```