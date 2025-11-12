# 📚 Latihan Soal Kontroler PID

Repository ini berisi 20 latihan soal lengkap tentang kontroler PID:
- **10 Soal** tentang Metode Ziegler-Nichols
- **10 Soal** tentang PID Umum

Setiap soal dilengkapi dengan **jawaban detail** dan **penjelasan lengkap**.

---

## 📋 Daftar Isi

- [Bagian A: Metode Ziegler-Nichols](#bagian-a-metode-ziegler-nichols)
- [Bagian B: PID Umum](#bagian-b-pid-umum)
- [Referensi](#referensi)

---

# BAGIAN A: METODE ZIEGLER-NICHOLS

## 📖 Pengantar Metode Ziegler-Nichols

Metode Ziegler-Nichols adalah teknik tuning kontroler PID yang paling populer. Ada dua metode utama:

1. **Metode Osilasi (Ultimate Gain Method)** - Menggunakan Ku dan Tu
2. **Metode Kurva Reaksi (Process Reaction Curve)** - Menggunakan L dan T

### Tabel Aturan Ziegler-Nichols

**Metode Osilasi:**

| Kontroler | Kp      | Ti      | Td      |
|-----------|---------|---------|---------|
| P         | 0.5 Ku  | ∞       | 0       |
| PI        | 0.45 Ku | Tu/1.2  | 0       |
| PID       | 0.6 Ku  | Tu/2    | Tu/8    |

**Metode Kurva Reaksi:**

| Kontroler | Kp      | Ti      | Td      |
|-----------|---------|---------|---------|
| P         | T/L     | ∞       | 0       |
| PI        | 0.9T/L  | L/0.3   | 0       |
| PID       | 1.2T/L  | 2L      | 0.5L    |

---

## SOAL 1: Metode Osilasi - Sistem Kontrol Suhu

### 📝 Soal

Sebuah sistem kontrol suhu pada reaktor kimia akan dikontrol menggunakan kontroler PID. Dari percobaan yang dilakukan dengan menggunakan kontroler proporsional saja (Ki = 0, Kd = 0), diperoleh data sebagai berikut:
- Gain kritis (Ku) = 8
- Periode osilasi kritis (Tu) = 2 detik

**Tentukan parameter PID (Kp, Ki, Kd) menggunakan metode Ziegler-Nichols!**

### ✅ Jawaban

**Untuk Kontroler PID:**

**1. Menghitung Kp:**
```
Kp = 0.6 × Ku
Kp = 0.6 × 8
Kp = 4.8
```

**2. Menghitung Ti:**
```
Ti = Tu / 2
Ti = 2 / 2
Ti = 1 detik
```

**3. Menghitung Ki:**
```
Ki = Kp / Ti
Ki = 4.8 / 1
Ki = 4.8
```

**4. Menghitung Td:**
```
Td = Tu / 8
Td = 2 / 8
Td = 0.25 detik
```

**5. Menghitung Kd:**
```
Kd = Kp × Td
Kd = 4.8 × 0.25
Kd = 1.2
```

**HASIL AKHIR:**
- **Kp = 4.8**
- **Ki = 4.8**
- **Kd = 1.2**

### 💡 Penjelasan

Metode osilasi Ziegler-Nichols menggunakan data dari percobaan dengan kontroler P murni yang dibuat berosilasi. Parameter Ku adalah gain dimana sistem mulai berosilasi stabil (sustained oscillation), dan Tu adalah periode osilasi tersebut. Rumus empiris ZN memberikan starting point yang baik untuk tuning lebih lanjut.

---

## SOAL 2: Metode Kurva Reaksi - Sistem Motor DC

### 📝 Soal

Sebuah sistem kontrol kecepatan motor DC diuji dengan memberikan input step. Dari kurva responsnya diperoleh:
- Delay time (L) = 0.5 detik
- Time constant (T) = 2 detik

**Hitung parameter PID menggunakan metode kurva reaksi Ziegler-Nichols!**

### ✅ Jawaban

**Untuk Kontroler PID:**

**1. Menghitung Kp:**
```
Kp = 1.2 × T / L
Kp = 1.2 × 2 / 0.5
Kp = 1.2 × 4
Kp = 4.8
```

**2. Menghitung Ti:**
```
Ti = 2 × L
Ti = 2 × 0.5
Ti = 1 detik
```

**3. Menghitung Ki:**
```
Ki = Kp / Ti
Ki = 4.8 / 1
Ki = 4.8
```

**4. Menghitung Td:**
```
Td = 0.5 × L
Td = 0.5 × 0.5
Td = 0.25 detik
```

**5. Menghitung Kd:**
```
Kd = Kp × Td
Kd = 4.8 × 0.25
Kd = 1.2
```

**HASIL AKHIR:**
- **Kp = 4.8**
- **Ki = 4.8**
- **Kd = 1.2**

### 💡 Penjelasan

Metode kurva reaksi menggunakan respon open-loop terhadap step input. Parameter L (lag/delay time) adalah waktu tunda sistem, dan T (time constant) adalah konstanta waktu sistem. Dari kurva S-shape, kita menggambar garis singgung pada titik infleksi untuk mendapatkan L dan T. Metode ini cocok untuk sistem yang tidak bisa dibuat berosilasi dengan aman.

---

## SOAL 3: Perbandingan P, PI, dan PID

### 📝 Soal

Sebuah sistem proses memiliki karakteristik:
- Ku = 12
- Tu = 4 detik

**Hitung parameter untuk kontroler P, PI, dan PID menggunakan metode osilasi Ziegler-Nichols!**

### ✅ Jawaban

**KONTROLER P:**
```
Kp = 0.5 × Ku
Kp = 0.5 × 12
Kp = 6
```

**Hasil P:**
- **Kp = 6**
- **Ki = 0**
- **Kd = 0**

---

**KONTROLER PI:**
```
Kp = 0.45 × Ku
Kp = 0.45 × 12
Kp = 5.4

Ti = Tu / 1.2
Ti = 4 / 1.2
Ti = 3.33 detik

Ki = Kp / Ti
Ki = 5.4 / 3.33
Ki = 1.62
```

**Hasil PI:**
- **Kp = 5.4**
- **Ki = 1.62**
- **Kd = 0**

---

**KONTROLER PID:**
```
Kp = 0.6 × Ku
Kp = 0.6 × 12
Kp = 7.2

Ti = Tu / 2
Ti = 4 / 2
Ti = 2 detik

Ki = Kp / Ti
Ki = 7.2 / 2
Ki = 3.6

Td = Tu / 8
Td = 4 / 8
Td = 0.5 detik

Kd = Kp × Td
Kd = 7.2 × 0.5
Kd = 3.6
```

**Hasil PID:**
- **Kp = 7.2**
- **Ki = 3.6**
- **Kd = 3.6**

### 💡 Penjelasan

**Perbandingan karakteristik:**
- **Kontroler P**: Paling sederhana, respons cepat, tapi akan ada steady-state error permanen
- **Kontroler PI**: Menghilangkan steady-state error, sedikit lebih lambat dari P, cocok untuk sistem yang tidak perlu respons sangat cepat
- **Kontroler PID**: Respons paling cepat dan akurat, derivative term memprediksi error masa depan, tapi lebih kompleks dan sensitif terhadap noise

---

## SOAL 4: Sistem Kontrol Level - Metode Kurva Reaksi

### 📝 Soal

Sebuah tangki air dikontrol levelnya. Dari uji open-loop diperoleh:
- L = 1.5 detik
- T = 6 detik

**Tentukan parameter kontroler PI dan PID menggunakan metode kurva reaksi!**

### ✅ Jawaban

**KONTROLER PI:**
```
Kp = 0.9 × T / L
Kp = 0.9 × 6 / 1.5
Kp = 0.9 × 4
Kp = 3.6

Ti = L / 0.3
Ti = 1.5 / 0.3
Ti = 5 detik

Ki = Kp / Ti
Ki = 3.6 / 5
Ki = 0.72
```

**Hasil PI:**
- **Kp = 3.6**
- **Ki = 0.72**
- **Kd = 0**

---

**KONTROLER PID:**
```
Kp = 1.2 × T / L
Kp = 1.2 × 6 / 1.5
Kp = 1.2 × 4
Kp = 4.8

Ti = 2 × L
Ti = 2 × 1.5
Ti = 3 detik

Ki = Kp / Ti
Ki = 4.8 / 3
Ki = 1.6

Td = 0.5 × L
Td = 0.5 × 1.5
Td = 0.75 detik

Kd = Kp × Td
Kd = 4.8 × 0.75
Kd = 3.6
```

**Hasil PID:**
- **Kp = 4.8**
- **Ki = 1.6**
- **Kd = 3.6**

### 💡 Penjelasan

Untuk sistem kontrol level yang relatif lambat (T besar dibanding L), kontroler PI sering sudah cukup baik. Rasio T/L = 4 menunjukkan sistem yang cukup mudah dikontrol. PID memberikan respon lebih cepat tetapi perlu dipertimbangkan noise pada derivative term, terutama jika sensor level memiliki noise tinggi.

---

## SOAL 5: Konversi Parameter Standard ke Parallel

### 📝 Soal

Hasil tuning ZN metode osilasi menghasilkan parameter dalam bentuk standard (ISA):
- Kp = 5
- Ti = 2 detik
- Td = 0.5 detik

**Konversikan ke bentuk parallel (Kp, Ki, Kd)!**

### ✅ Jawaban

**Rumus Konversi dari Standard ke Parallel:**

Bentuk Standard (ISA):
```
u(t) = Kp × [e(t) + (1/Ti)∫e(t)dt + Td × de(t)/dt]
```

Bentuk Parallel (Independent):
```
u(t) = Kp×e(t) + Ki×∫e(t)dt + Kd×de(t)/dt
```

**Perhitungan:**

**1. Kp tetap sama:**
```
Kp(parallel) = Kp(standard)
Kp = 5
```

**2. Menghitung Ki:**
```
Ki = Kp / Ti
Ki = 5 / 2
Ki = 2.5
```

**3. Menghitung Kd:**
```
Kd = Kp × Td
Kd = 5 × 0.5
Kd = 2.5
```

**HASIL AKHIR:**
- **Kp = 5**
- **Ki = 2.5**
- **Kd = 2.5**

### 💡 Penjelasan

Ada beberapa bentuk persamaan PID yang umum digunakan:
1. **Standard/ISA Form**: Menggunakan Ti (integral time) dan Td (derivative time)
2. **Parallel/Independent Form**: Menggunakan Ki dan Kd langsung
3. **Series/Interacting Form**: Bentuk lain yang digunakan kontroler analog lama

Penting mengetahui bentuk mana yang digunakan kontroler Anda karena nilai numerik yang sama bisa memberikan hasil berbeda di bentuk yang berbeda.

---

## SOAL 6: Fine Tuning dari Hasil ZN

### 📝 Soal

Hasil tuning ZN awal memberikan:
- Kp = 6
- Ki = 3
- Kd = 1.5

Tetapi sistem masih overshoot 30%. Untuk mengurangi overshoot, parameter mana yang harus diubah dan bagaimana?

**Berikan rekomendasi fine tuning!**

### ✅ Jawaban

**Analisis Masalah:**
- Overshoot 30% masih terlalu tinggi (target ideal < 10-20%)
- Perlu mengurangi agresivitas kontroler

**Rekomendasi Fine Tuning:**

**Opsi 1: Mengurangi Kp (Paling Efektif)**
```
Kp_baru = 0.8 × Kp_lama
Kp_baru = 0.8 × 6
Kp_baru = 4.8

Pertahankan: Ki = 3, Kd = 1.5
```

**Opsi 2: Menambah Kd (Alternatif)**
```
Kd_baru = 1.3 × Kd_lama
Kd_baru = 1.3 × 1.5
Kd_baru = 1.95

Pertahankan: Kp = 6, Ki = 3
```

**Opsi 3: Kombinasi (Paling Halus)**
```
Kp_baru = 0.9 × 6 = 5.4
Kd_baru = 1.2 × 1.5 = 1.8
Ki tetap = 3
```

**Rekomendasi Terbaik: Opsi 3**
- **Kp = 5.4**
- **Ki = 3**
- **Kd = 1.8**

### 💡 Penjelasan

**Efek setiap parameter terhadap overshoot:**
- **Mengurangi Kp**: Mengurangi overshoot secara langsung, tapi respons jadi lebih lambat
- **Menambah Kd**: Meredam overshoot dengan memprediksi error, efektif tapi sensitif noise
- **Mengurangi Ki**: Efek minimal terhadap overshoot, lebih mempengaruhi steady-state

**Aturan praktis fine tuning:**
- Jika overshoot berlebihan: Turunkan Kp 10-20% atau naikkan Kd 20-30%
- Jika terlalu lambat: Naikkan Kp 10-20%
- Jika ada steady-state error: Naikkan Ki
- Jika oscillatory: Turunkan Kp dan Ki

---

## SOAL 7: Sistem dengan Waktu Tunda Besar

### 📝 Soal

Sebuah heat exchanger memiliki karakteristik:
- L = 5 detik (waktu tunda besar)
- T = 10 detik

**Hitung parameter PID dan analisis apakah sistem ini mudah dikontrol!**

### ✅ Jawaban

**Perhitungan PID (Metode Kurva Reaksi):**

```
Kp = 1.2 × T / L
Kp = 1.2 × 10 / 5
Kp = 2.4

Ti = 2 × L
Ti = 2 × 5
Ti = 10 detik

Ki = Kp / Ti
Ki = 2.4 / 10
Ki = 0.24

Td = 0.5 × L
Td = 0.5 × 5
Td = 2.5 detik

Kd = Kp × Td
Kd = 2.4 × 2.5
Kd = 6
```

**HASIL:**
- **Kp = 2.4**
- **Ki = 0.24**
- **Kd = 6**

**Analisis Kontrol:**

**Rasio T/L:**
```
T/L = 10/5 = 2
```

**Interpretasi:**
- **T/L < 2**: Sistem SULIT dikontrol (dominated by dead time)
- **T/L = 2-4**: Sistem SEDANG
- **T/L > 4**: Sistem MUDAH dikontrol

**Kesimpulan:**
Sistem ini berada di batas antara sulit dan sedang (T/L = 2). Waktu tunda 5 detik cukup besar, sehingga:
- Sistem akan lambat merespons
- Overshoot mungkin terjadi
- Perlu tuning hati-hati
- Pertimbangkan menggunakan kontrol lanjutan seperti Smith Predictor

### 💡 Penjelasan

Waktu tunda (dead time/delay) adalah musuh terbesar dalam kontrol. Sistem dengan dead time besar sulit dikontrol karena kontroler tidak bisa langsung melihat efek aksinya. Dalam kasus ini, derivative term (Kd = 6) sangat besar untuk mengkompensasi delay, tetapi ini bisa membuat sistem sensitif terhadap noise.

---

## SOAL 8: Sistem Fast Response

### 📝 Soal

Sebuah servo motor positioning memiliki:
- Ku = 20
- Tu = 0.2 detik

**Hitung parameter PID dan bandingkan dengan sistem soal 1!**

### ✅ Jawaban

**Perhitungan PID:**

```
Kp = 0.6 × Ku
Kp = 0.6 × 20
Kp = 12

Ti = Tu / 2
Ti = 0.2 / 2
Ti = 0.1 detik

Ki = Kp / Ti
Ki = 12 / 0.1
Ki = 120

Td = Tu / 8
Td = 0.2 / 8
Td = 0.025 detik

Kd = Kp × Td
Kd = 12 × 0.025
Kd = 0.3
```

**HASIL:**
- **Kp = 12**
- **Ki = 120**
- **Kd = 0.3**

**Perbandingan dengan Soal 1:**

| Parameter | Soal 1 (Lambat) | Soal 8 (Cepat) | Rasio |
|-----------|----------------|----------------|-------|
| Tu        | 2 detik        | 0.2 detik      | 10x   |
| Kp        | 4.8            | 12             | 2.5x  |
| Ki        | 4.8            | 120            | 25x   |
| Kd        | 1.2            | 0.3            | 0.25x |

### 💡 Penjelasan

**Karakteristik Sistem Cepat:**
- Tu sangat kecil (0.2 detik) menunjukkan sistem sangat responsif
- Ki sangat besar (120) karena Ti kecil, integral bekerja sangat agresif
- Kd relatif kecil (0.3) karena sistem sudah cepat, tidak butuh banyak prediksi
- Kp besar (12) untuk respons cepat

**Tantangan Sistem Cepat:**
- Sensitif terhadap noise (Ki besar bisa meng-amplifikasi noise)
- Bisa memerlukan filter pada derivative
- Perlu sampling rate sangat tinggi untuk implementasi digital
- Actuator harus mampu respons cepat

---

## SOAL 9: Identifikasi Parameter dari Respon Grafik

### 📝 Soal

Dari kurva respon step suatu sistem diperoleh informasi:
- Output mulai naik setelah 2 detik (delay)
- Output mencapai 63.2% dari nilai akhir pada t = 7 detik
- Output final = 100%

**Identifikasi L dan T, kemudian hitung parameter PID!**

### ✅ Jawaban

**Identifikasi Parameter:**

**1. Delay Time (L):**
```
L = waktu ketika output mulai naik
L = 2 detik
```

**2. Time Constant (T):**
```
Pada sistem orde-1, output mencapai 63.2% pada t = L + T

t(63.2%) = L + T
7 = 2 + T
T = 5 detik
```

**Perhitungan PID:**

```
Kp = 1.2 × T / L
Kp = 1.2 × 5 / 2
Kp = 3

Ti = 2 × L
Ti = 2 × 2
Ti = 4 detik

Ki = Kp / Ti
Ki = 3 / 4
Ki = 0.75

Td = 0.5 × L
Td = 0.5 × 2
Td = 1 detik

Kd = Kp × Td
Kd = 3 × 1
Kd = 3
```

**HASIL:**
- **L = 2 detik**
- **T = 5 detik**
- **Kp = 3**
- **Ki = 0.75**
- **Kd = 3**

### 💡 Penjelasan

**Metode Identifikasi Parameter:**
1. **L (Delay Time)**: Waktu dari input step sampai output mulai berubah
2. **T (Time Constant)**: Pada sistem orde-1, waktu yang dibutuhkan untuk mencapai 63.2% dari nilai akhir setelah delay
3. Alternatif: Gunakan metode tangent line pada titik infleksi

**Fakta Penting:**
- 63.2% adalah karakteristik sistem orde-1 (1 - 1/e ≈ 0.632)
- 95% tercapai pada t = L + 3T
- 99% tercapai pada t = L + 5T

---

## SOAL 10: Modifikasi ZN untuk Reduce Overshoot

### 📝 Soal

Parameter ZN original memberikan overshoot 50-60% yang terlalu besar untuk aplikasi industri. Jika hasil tuning ZN adalah:
- Kp = 10
- Ki = 5
- Kd = 2.5

**Gunakan metode "No Overshoot" Ziegler-Nichols dengan modifikasi: Kp_new = 0.33×Kp, Ki_new = 0.67×Ki, Kd_new = 0.33×Kd**

### ✅ Jawaban

**Perhitungan Parameter Modifikasi:**

**1. Kp modifikasi:**
```
Kp_new = 0.33 × Kp_original
Kp_new = 0.33 × 10
Kp_new = 3.3
```

**2. Ki modifikasi:**
```
Ki_new = 0.67 × Ki_original
Ki_new = 0.67 × 5
Ki_new = 3.35
```

**3. Kd modifikasi:**
```
Kd_new = 0.33 × Kd_original
Kd_new = 0.33 × 2.5
Kd_new = 0.825
```

**HASIL AKHIR:**
- **Kp = 3.3**
- **Ki = 3.35**
- **Kd = 0.825**

**Perbandingan:**

| Metode | Kp | Ki | Kd | Overshoot Estimasi |
|--------|----|----|----|--------------------|
| ZN Original | 10 | 5 | 2.5 | 50-60% |
| ZN Modified | 3.3 | 3.35 | 0.825 | 0-10% |

### 💡 Penjelasan

**Mengapa Modifikasi Diperlukan:**
- ZN original dirancang tahun 1942 untuk sistem industri yang slow-moving
- Memberikan respons cepat tapi overshoot besar (50-60%)
- Industri modern lebih mengutamakan stability daripada speed

**Metode Modifikasi Umum:**

**1. Pessen Integral Rule:**
- Kp = 0.7 × Kp_ZN
- Ki = 0.4 × Ki_ZN
- Kd = 1.15 × Kd_ZN
- Hasil: Sedikit overshoot (~5%)

**2. Some Overshoot:**
- Kp = 0.33 × Kp_ZN
- Ki = 0.67 × Ki_ZN
- Kd = 0.33 × Kd_ZN
- Hasil: Minimal overshoot

**3. No Overshoot:**
- Kp = 0.2 × Kp_ZN
- Ki = 0.4 × Ki_ZN
- Kd = 0.2 × Kd_ZN
- Hasil: Tidak ada overshoot, tapi lambat

**Pemilihan Metode:**
- Untuk sistem kritis (medis, aerospace): No Overshoot
- Untuk aplikasi umum: Some Overshoot (soal ini)
- Untuk sistem yang perlu respons cepat: Pessen atau ZN original

---

# BAGIAN B: PID UMUM

## SOAL 11: Perhitungan Output PID Manual

### 📝 Soal

Sebuah kontroler PID memiliki parameter:
- Kp = 2
- Ki = 0.5
- Kd = 1

Pada suatu waktu:
- Error saat ini e(t) = 5
- Integral error ∫e(t)dt = 20
- Derivative error de(t)/dt = -2

**Hitung output kontroler u(t)!**

### ✅ Jawaban

**Persamaan PID (bentuk parallel):**
```
u(t) = Kp×e(t) + Ki×∫e(t)dt + Kd×de(t)/dt
```

**Perhitungan:**

**1. Komponen Proporsional:**
```
P = Kp × e(t)
P = 2 × 5
P = 10
```

**2. Komponen Integral:**
```
I = Ki × ∫e(t)dt
I = 0.5 × 20
I = 10
```

**3. Komponen Derivative:**
```
D = Kd × de(t)/dt
D = 1 × (-2)
D = -2
```

**4. Output Total:**
```
u(t) = P + I + D
u(t) = 10 + 10 + (-2)
u(t) = 18
```

**HASIL AKHIR:**
- **u(t) = 18**
- Komponen P = 10 (55.6%)
- Komponen I = 10 (55.6%)
- Komponen D = -2 (-11.1%)

### 💡 Penjelasan

**Interpretasi setiap komponen:**

**1. Proporsional (P = 10):**
- Sebanding langsung dengan error saat ini
- Error = 5, maka aksi proporsional = 10
- Semakin besar error, semakin besar aksi

**2. Integral (I = 10):**
- Akumulasi error masa lalu
- ∫e(t)dt = 20 menunjukkan ada error yang terakumulasi
- Bekerja menghilangkan steady-state error

**3. Derivative (D = -2):**
- Bernilai negatif karena de/dt = -2
- Error sedang mengecil (turun 2 per satuan waktu)
- D memberikan efek braking (rem) untuk mencegah overshoot

**Kesimpulan:**
Sistem sedang bergerak menuju setpoint (error mengecil), integral masih positif menunjukkan masih ada akumulasi error, tapi derivative memberi rem untuk mencegah overshoot.

---

## SOAL 12: Diskretisasi PID untuk Implementasi Digital

### 📝 Soal

Kontroler PID analog dengan parameter Kp=5, Ki=2, Kd=1 akan diimplementasikan dalam sistem digital dengan sampling time Ts = 0.1 detik.

**Konversi ke bentuk diskrit menggunakan metode Euler!**

### ✅ Jawaban

**Persamaan PID Analog:**
```
u(t) = Kp×e(t) + Ki×∫e(t)dt + Kd×de(t)/dt
```

**Metode Diskretisasi:**

**1. Proporsional (tidak berubah):**
```
P[k] = Kp × e[k]
P[k] = 5 × e[k]
```

**2. Integral (Metode Euler Forward):**
```
∫e(t)dt ≈ Σe[k] × Ts

I[k] = Ki × Σe[k] × Ts
I[k] = Ki × Ts × Σe[k]
I[k] = 2 × 0.1 × Σe[k]
I[k] = 0.2 × Σe[k]

atau dalam bentuk rekursif:
I[k] = I[k-1] + Ki × Ts × e[k]
I[k] = I[k-1] + 0.2 × e[k]
```

**3. Derivative (Metode Backward Difference):**
```
de(t)/dt ≈ (e[k] - e[k-1]) / Ts

D[k] = Kd × (e[k] - e[k-1]) / Ts
D[k] = 1 × (e[k] - e[k-1]) / 0.1
D[k] = 10 × (e[k] - e[k-1])
```

**Persamaan PID Diskrit Lengkap:**
```
u[k] = 5×e[k] + 0.2×Σe[k] + 10×(e[k] - e[k-1])
```

**Atau dalam bentuk velocity (incremental):**
```
Δu[k] = 5×(e[k]-e[k-1]) + 0.2×e[k] + 10×(e[k]-2×e[k-1]+e[k-2])

u[k] = u[k-1] + Δu[k]
```

**HASIL AKHIR:**
- **Kp_diskrit = 5**
- **Ki_diskrit = 0.2** (= Ki × Ts)
- **Kd_diskrit = 10** (= Kd / Ts)

### 💡 Penjelasan

**Penting untuk Implementasi Digital:**

1. **Sampling Time (Ts)** sangat mempengaruhi:
   - Ki diskrit = Ki analog × Ts (lebih kecil)
   - Kd diskrit = Kd analog / Ts (lebih besar)

2. **Pemilihan Ts:**
   - Rule of thumb: Ts ≤ Tu/10 atau Ts ≤ Td/10
   - Terlalu kecil: beban komputasi tinggi, noise pada D
   - Terlalu besar: performansi menurun, bisa tidak stabil

3. **Anti-Windup:**
   Untuk integral, perlu batasan agar tidak jenuh:
   ```
   if (I[k] > I_max) then I[k] = I_max
   if (I[k] < I_min) then I[k] = I_min
   ```

4. **Derivative Filtering:**
   Derivative sangat sensitif noise, perlu filter:
   ```
   D[k] = α×D[k-1] + (1-α)×Kd×(e[k]-e[k-1])/Ts
   ```
   dengan α = 0.7-0.9

---

## SOAL 13: Analisis Steady-State Error

### 📝 Soal

Sebuah sistem kontrol level tangki menggunakan kontroler P dengan Kp = 4. Fungsi transfer plant:
```
G(s) = 2 / (s + 1)
```

**Hitung steady-state error untuk input step unit!**

### ✅ Jawaban

**Fungsi Transfer Closed-Loop:**

```
        Kp × G(s)
T(s) = ---------------
       1 + Kp × G(s)

         4 × 2/(s+1)
T(s) = -----------------
       1 + 4 × 2/(s+1)

         8/(s+1)
T(s) = -------------
       (s+1+8)/(s+1)

         8
T(s) = -------
       s + 9
```

**Menghitung Steady-State Error:**

Untuk sistem tipe 0 dengan kontroler P:

```
           1
e_ss = ---------
       1 + Kp×K

dimana K = gain DC dari G(s)

G(s) = 2/(s+1)
K = G(0) = 2/1 = 2

       1
e_ss = -------
       1 + 4×2

       1
e_ss = ---
       9

e_ss = 0.111 atau 11.1%
```

**Verifikasi dengan Final Value Theorem:**
```
e_ss = lim s→0 [s × E(s)]

E(s) = R(s) - Y(s) = R(s) × [1 - T(s)]

Untuk R(s) = 1/s (step unit):

         1      8
E(s) = --- × -------
        s     s + 9

e_ss = lim s→0 [1/(s+9)]
e_ss = 1/9 = 0.111
```

**HASIL:**
- **Steady-state error = 0.111 atau 11.1%**
- Jika setpoint = 10 cm, maka level akhir = 8.89 cm
- Error permanen = 1.11 cm

### 💡 Penjelasan

**Kesimpulan Penting:**

1. **Kontroler P selalu memiliki steady-state error** untuk input step pada sistem tipe 0

2. **Cara mengurangi error:**
   - Naikkan Kp (tapi bisa menyebabkan overshoot/tidak stabil)
   - Tambahkan integral (gunakan PI atau PID)

3. **Dengan kontroler PI:**
   ```
   e_ss = 0 (integral menghilangkan error)
   ```

4. **Trade-off:**
   - P: Cepat tapi ada error
   - PI: No error tapi lebih lambat
   - PID: Cepat dan no error tapi kompleks

---

## SOAL 14: Integral Windup Problem

### 📝 Soal

Kontroler PI dengan Kp=5, Ki=2 mengontrol valve yang saturasi di 0-100%. Setpoint berubah dari 20% ke 80%. Selama 5 detik pertama, error = 60%.

**Hitung akumulasi integral dan jelaskan masalah yang terjadi!**

### ✅ Jawaban

**Perhitungan Akumulasi Integral:**

```
Error = 60% (konstan selama 5 detik)
Ki = 2

∫e(t)dt dari t=0 sampai t=5:
∫e(t)dt = 60 × 5 = 300 (%·s)

Komponen Integral:
I = Ki × ∫e(t)dt
I = 2 × 300
I = 600%
```

**Output Kontroler:**
```
u(t) = Kp×e(t) + Ki×∫e(t)dt

Pada t = 5 detik:
P = 5 × 60 = 300%
I = 600%

u(5) = 300 + 600 = 900%
```

**MASALAH: Integral Windup!**

**Analisis:**
1. Valve maksimal hanya 100%
2. Output kontroler menuntut 900%
3. Aktuator saturasi di 100%
4. Integral terus mengakumulasi error
5. Ketika mencapai setpoint, integral sangat besar
6. Menyebabkan **overshoot besar** dan **recovery lambat**

**Solusi Anti-Windup:**

**Metode 1: Back-Calculation**
```
if (u > u_max) then
    I = I - (Ki/Kb)×(u - u_max)
end if

dimana Kb = back-calculation gain (biasa = Ki atau Kp)
```

**Metode 2: Conditional Integration**
```
if (u < u_max AND u > u_min) then
    I = I + Ki×e(t)×dt
end if
```

**Metode 3: Clamping**
```
if (I > I_max) then I = I_max
if (I < I_min) then I = I_min

I_max ≈ u_max - Kp×e_max
I_min ≈ u_min - Kp×e_min
```

**Implementasi untuk Soal Ini:**

Dengan clamping (I_max = 100):
```
I seharusnya dibatasi:
I_max = 100% (valve max)

Jadi I tidak boleh > 100%
Integral berhenti akumulasi saat saturasi
```

### 💡 Penjelasan

**Kapan Integral Windup Terjadi:**
- Perubahan setpoint besar
- Gangguan besar
- Aktuator mencapai limit
- Sistem start-up

**Gejala Integral Windup:**
- Overshoot sangat besar
- Oscillation berkepanjangan
- Waktu settling sangat lama
- Response asimetris

**Prevention:**
- Selalu implementasikan anti-windup di PID
- Batasi akumulasi integral
- Monitor saturasi aktuator

---

## SOAL 15: Derivative Kick Problem

### 📝 Soal

Kontroler PID dengan Kp=3, Ki=1, Kd=2 mengontrol posisi. Pada t=0, setpoint berubah instant dari 0 ke 100 unit.

**Hitung derivative kick dan berikan solusi!**

### ✅ Jawaban

**Analisis Error:**

```
Setpoint: r(t) = 0 untuk t<0, r(t) = 100 untuk t≥0
Output: y(t) = 0 (belum berubah saat t=0⁺)

Error:
e(t) = r(t) - y(t)
e(0⁻) = 0 - 0 = 0
e(0⁺) = 100 - 0 = 100
```

**Derivative Error:**
```
de(t)/dt di t=0:

de/dt = [e(0⁺) - e(0⁻)] / Δt
de/dt = [100 - 0] / 0⁺
de/dt → ∞ (sangat besar!)
```

**Output Derivative:**
```
D = Kd × de/dt
D = 2 × ∞
D → ∞
```

**MASALAH: Derivative Kick!**

**Efek:**
- Output kontroler melompat sangat tinggi
- Aktuator bisa rusak
- Sistem shock
- Overshoot ekstrem

**SOLUSI 1: Derivative on Measurement (Recommended)**

```
Jangan hitung derivative dari error, tapi dari output:

D = -Kd × dy(t)/dt

Persamaan PID menjadi:
u(t) = Kp×e(t) + Ki×∫e(t)dt - Kd×dy(t)/dt
```

**Perhitungan dengan Solusi 1:**
```
Saat setpoint berubah:
- Error langsung = 100
- Output y masih = 0
- dy/dt = 0 (output belum bergerak)

P = 3 × 100 = 300
I = 0 (belum ada akumulasi)
D = -2 × 0 = 0

u(0⁺) = 300 + 0 + 0 = 300
```

**SOLUSI 2: Setpoint Ramping**

```
Jangan ubah setpoint instant, gunakan ramp:

r(t) = r_awal + (r_target - r_awal) × t/T_ramp

untuk T_ramp = 1 detik:
r(t) = 0 + 100×t/1 = 100t  (untuk 0≤t≤1)

de/dt = dr/dt - dy/dt
de/dt = 100 - 0 = 100 (terbatas!)

D = 2 × 100 = 200 (reasonable)
```

**SOLUSI 3: Setpoint Filtering**

```
Gunakan first-order filter pada setpoint:

r_filtered(s) = r(s) / (τ×s + 1)

dengan τ = 0.1-0.5 detik
```

### 💡 Penjelasan

**Perbandingan Solusi:**

| Solusi | Keuntungan | Kerugian |
|--------|------------|----------|
| Derivative on Measurement | Tidak ada kick, mudah implementasi | Derivative tidak merespons setpoint change |
| Setpoint Ramping | Natural, smooth | Respons lebih lambat |
| Setpoint Filtering | Good compromise | Perlu tuning τ |

**Rekomendasi:**
- **Industri**: Derivative on Measurement (paling umum)
- **Motion Control**: Setpoint Ramping
- **Fast Response**: Setpoint Filtering

**Note:**
Kebanyakan PID komersial sudah menggunakan "derivative on measurement" secara default!

---

## SOAL 16: Efek Noise pada Derivative

### 📝 Soal

Sensor posisi memiliki noise ±0.1 unit dengan frekuensi tinggi. Kontroler PID: Kp=5, Ki=2, Kd=3, sampling time Ts=0.01 detik.

**Hitung worst-case noise amplification pada output!**

### ✅ Jawaban

**Analisis Noise pada Derivative:**

**Skenario Worst-Case:**
```
Measurement dengan noise:
y[k-1] = 10.0 + 0.1 = 10.1 (noise positif)
y[k] = 10.0 - 0.1 = 9.9 (noise negatif)

Swing total = 0.2 unit dalam 0.01 detik
```

**Perhitungan Derivative:**
```
dy/dt ≈ (y[k] - y[k-1]) / Ts
dy/dt = (9.9 - 10.1) / 0.01
dy/dt = -0.2 / 0.01
dy/dt = -20 unit/detik
```

**Output Derivative (untuk PID on measurement):**
```
D = -Kd × dy/dt
D = -3 × (-20)
D = 60 unit
```

**Worst-Case Swing:**
```
Dari noise +0.1 ke -0.1:
D_swing = 2 × 60 = 120 unit
```

**Noise Amplification Factor:**
```
Input noise = 0.2 unit peak-to-peak
Output swing = 120 unit

Amplification = 120 / 0.2 = 600×
```

**MASALAH BESAR!**

**Solusi 1: Derivative Filtering**

```
Low-pass filter pada derivative:

D_filtered[k] = α×D_filtered[k-1] + (1-α)×D_raw[k]

dengan α = 0.8-0.9

Untuk α = 0.8:
Time constant τ_filter ≈ 5×Ts = 0.05 detik

D_filtered[0] = 0.8×0 + 0.2×60 = 12
D_filtered[1] = 0.8×12 + 0.2×60 = 21.6
...steady state ≈ 60 tapi dengan smoothing
```

**Solusi 2: Increase Sampling Time**

```
Naikkan Ts menjadi 0.1 detik:

dy/dt = -0.2 / 0.1 = -2 unit/detik
D = -3 × (-2) = 6 unit

Amplification = 60 / 0.2 = 30× (lebih baik!)
```

**Solusi 3: Reduce Kd**

```
Kurangi Kd dari 3 menjadi 1:

D = -1 × (-20) = 20 unit
Amplification = 200× (masih tinggi tapi lebih baik)
```

**Kombinasi Optimal:**
```
- Ts = 0.05 detik (5× lebih besar)
- Kd = 1.5 (50% lebih kecil)
- Filter dengan α = 0.85

Result:
dy/dt = -0.2/0.05 = -4
D_raw = -1.5×(-4) = 6
D_filtered ≈ 5 (setelah filter)

Amplification = 50× (acceptable!)
```

### 💡 Penjelasan

**Prinsip Penting:**

1. **Derivative amplifies noise** by factor of 1/Ts
2. **Trade-off:**
   - Ts kecil: Respons cepat, noise besar
   - Ts besar: Respons lambat, noise kecil

3. **Aturan Praktis:**
   - Jika sensor noisy, pertimbangkan PI saja (tanpa D)
   - Jika perlu D, HARUS ada filter
   - Ts minimum = 10× periode noise

4. **Filter Parameter:**
   - α terlalu besar (>0.95): filtering bagus, lag besar
   - α terlalu kecil (<0.7): filtering kurang efektif
   - Sweet spot: α = 0.8-0.9

---

## SOAL 17: Bumpless Transfer

### 📝 Soal

Sistem kontrol level tangki berjalan di mode manual dengan output 45%. Operator ingin switch ke mode auto (PID). Saat switch, kondisi:
- PV (Process Variable) = 60%
- SP (Setpoint) = 65%
- Parameter PID: Kp=2, Ki=1, Kd=0.5

**Hitung inisialisasi yang benar untuk bumpless transfer!**

### ✅ Jawaban

**Analisis Kondisi Saat Switch:**

```
Error saat switch:
e = SP - PV
e = 65 - 60
e = 5%

Output manual sebelum switch:
u_manual = 45%
```

**MASALAH jika tanpa inisialisasi:**

```
Output PID langsung dihitung:
P = Kp × e = 2 × 5 = 10%
I = 0 (integral belum diinit)
D = 0 (belum ada history)

u_PID = 10 + 0 + 0 = 10%

BUMP = u_PID - u_manual = 10 - 45 = -35%
```

Penurunan output 35% secara tiba-tiba!

**SOLUSI: Bumpless Transfer**

**Metode 1: Integral Pre-loading**

```
Inisialisasi integral agar output sama:

u_manual = P + I + D
45 = 10 + I + 0
I = 45 - 10
I = 35%

Jadi:
I_initial = 35%

Dalam variabel integral:
∫e(t)dt = I / Ki
∫e(t)dt = 35 / 1
∫e(t)dt = 35 %·s
```

**Verifikasi:**
```
Saat pertama kali PID aktif:
P = 2 × 5 = 10%
I = 35% (dari preload)
D = 0

u_PID = 10 + 35 + 0 = 45%

Bump = 45 - 45 = 0% ✓ (smooth!)
```

**Metode 2: Tracking Mode**

```
Selama manual mode:
- PID tetap running di background
- Integral di-track agar output = manual output
- Saat switch: seamless transition

Implementation:
I_track = u_manual - Kp×e - Kd×de/dt
I_track = 45 - 10 - 0
I_track = 35%
```

**HASIL INISIALISASI:**
- **∫e(t)dt_initial = 35 %·s**
- **I_initial = 35%**
- **P = 10%**
- **D = 0%**
- **u_total = 45%** ✓

### 💡 Penjelasan

**Pentingnya Bumpless Transfer:**

1. **Tanpa bumpless:** Output bisa melompat ±50%
   - Aktuator shock
   - Proses terganggu
   - Bisa tidak aman

2. **Dengan bumpless:** Output kontinyu
   - Smooth transition
   - Proses stabil
   - Operator confidence

**Implementasi di PLC/DCS:**

```
IF (Mode == MANUAL) THEN
    // Track mode
    I_sum = u_manual - Kp×error - Kd×derror
    
ELSEIF (Mode == AUTO) THEN
    // Normal PID
    u_PID = Kp×error + I_sum + Kd×derror
    
    // Anti-windup
    IF (u_PID > 100) THEN
        I_sum = 100 - Kp×error - Kd×derror
        u_PID = 100
    ENDIF
ENDIF
```

**Best Practice:**
- Selalu implementasikan bumpless transfer
- Combine dengan anti-windup
- Test transisi manual↔auto secara rutin

---

## SOAL 18: Cascade Control Setup

### 📝 Soal

Sistem kontrol suhu ruangan menggunakan cascade control:
- Primary loop: Suhu ruangan (slow)
- Secondary loop: Suhu supply air (fast)

Data sistem:
- Primary: L₁=10s, T₁=100s
- Secondary: L₂=1s, T₂=5s

**Hitung parameter PID untuk kedua loop menggunakan metode kurva reaksi ZN!**

### ✅ Jawaban

**PRIMARY LOOP (Outer/Master - Temperature Control):**

```
Parameter sistem:
L₁ = 10 detik
T₁ = 100 detik

Kontroler PI (lebih cocok untuk slow loop):

Kp₁ = 0.9 × T₁ / L₁
Kp₁ = 0.9 × 100 / 10
Kp₁ = 9

Ti₁ = L₁ / 0.3
Ti₁ = 10 / 0.3
Ti₁ = 33.3 detik

Ki₁ = Kp₁ / Ti₁
Ki₁ = 9 / 33.3
Ki₁ = 0.27

Kd₁ = 0 (PI controller)
```

**HASIL PRIMARY:**
- **Kp₁ = 9**
- **Ki₁ = 0.27**
- **Kd₁ = 0**

---

**SECONDARY LOOP (Inner/Slave - Supply Air Control):**

```
Parameter sistem:
L₂ = 1 detik
T₂ = 5 detik

Kontroler PID (fast loop perlu derivative):

Kp₂ = 1.2 × T₂ / L₂
Kp₂ = 1.2 × 5 / 1
Kp₂ = 6

Ti₂ = 2 × L₂
Ti₂ = 2 × 1
Ti₂ = 2 detik

Ki₂ = Kp₂ / Ti₂
Ki₂ = 6 / 2
Ki₂ = 3

Td₂ = 0.5 × L₂
Td₂ = 0.5 × 1
Td₂ = 0.5 detik

Kd₂ = Kp₂ × Td₂
Kd₂ = 6 × 0.5
Kd₂ = 3
```

**HASIL SECONDARY:**
- **Kp₂ = 6**
- **Ki₂ = 3**
- **Kd₂ = 3**

---

**TUNING SEQUENCE:**

```
Langkah 1: Tune secondary loop DULU (inner loop)
- Primary loop di manual
- Set secondary setpoint
- Tune sampai respons bagus

Langkah 2: Tune primary loop (outer loop)
- Secondary loop sudah aktif
- Secondary loop menjadi bagian dari plant
- Tune primary untuk respons keseluruhan
```

**ATURAN CASCADE:**

```
1. Secondary loop harus 3-10× lebih cepat:
   T₁/T₂ = 100/5 = 20× ✓ (bagus!)

2. Tidak ada derivative di primary (slow loop)
   
3. Full PID di secondary (fast disturbance rejection)

4. Primary output = Secondary setpoint
```

### 💡 Penjelasan

**Keuntungan Cascade:**

1. **Faster disturbance rejection** pada secondary
2. **Better control** overall
3. **Mengatasi nonlinearity** di inner loop

**Kapan Menggunakan Cascade:**

✓ Ada variabel intermediate yang bisa diukur
✓ Secondary loop jauh lebih cepat dari primary
✓ Disturbance utama mempengaruhi secondary

**Contoh Aplikasi:**
- Reaktor: Temp ← Jacket Temp ← Valve
- Furnace: Temp ← Flow ← Valve
- Level: Level ← Flow ← Pump Speed

---

## SOAL 19: Feedforward + Feedback Control

### 📝 Soal

Heat exchanger dengan:
- Feedback PID: Kp=5, Ki=1, Kd=2
- Measurable disturbance: Flow rate (F)
- Feedforward gain: Kff = 0.8

Flow berubah dari 100 ke 120 L/min (step). Error sebelum gangguan = 0.

**Hitung aksi kontroler saat gangguan terjadi dengan dan tanpa feedforward!**

### ✅ Jawaban

**TANPA FEEDFORWARD (Feedback Only):**

```
Saat flow berubah, temperature turun (disturbance)
Kontroler hanya bereaksi setelah error muncul

Asumsi: Temperature turun 5°C (error = +5°C)

Response time:
P = Kp × e = 5 × 5 = 25%
I = 0 (belum akumulasi)
D = Kd × de/dt = 2 × 5 = 10%

u_feedback = 25 + 0 + 10 = 35%

Tapi ini SETELAH error terjadi!
Temperature sudah drop dulu.
```

---

**DENGAN FEEDFORWARD:**

```
Gangguan terdeteksi SEBELUM mempengaruhi output!

Perubahan flow:
ΔF = 120 - 100 = 20 L/min

Aksi feedforward:
u_ff = Kff × ΔF
u_ff = 0.8 × 20
u_ff = 16%

LANGSUNG ditambahkan ke output:
u_total = u_feedback + u_ff
u_total = 0 + 16 = 16%

Ini terjadi INSTANT saat flow berubah!
Temperature hampir tidak turun.
```

---

**PERBANDINGAN:**

```
                  | Feedback Only | FF + FB    |
-------------------|---------------|------------|
Waktu deteksi      | Setelah error | Instant    |
Temp drop maksimal | 5°C           | 0.5°C      |
Recovery time      | 20 detik      | 3 detik    |
Error integral     | 50°C·s        | 5°C·s      |
```

**DYNAMIC COMPENSATION:**

```
Jika ada lag di actuator (τ = 2 detik):

Feedforward dinamis:
            Kff
Gff(s) = ---------
         τ×s + 1

         0.8
Gff(s) = -------
         2s + 1

Ini memberikan leading action untuk kompensasi lag.
```

**TUNING Kff:**

```
Metode trial-and-error:
1. Buat step change di disturbance
2. Observe output deviation
3. Adjust Kff:
   - Jika undershoot: naikkan Kff
   - Jika overshoot: turunkan Kff
   - Target: minimal deviation

Optimal Kff untuk sistem ini: 0.8
```

### 💡 Penjelasan

**Prinsip Feedforward:**

1. **Proactive**, bukan reactive
2. **Mengukur disturbance**, bukan error
3. **Cepat**, tidak ada delay
4. **Open-loop**, butuh model akurat

**Kombinasi FF + FB Ideal:**

```
u_total = u_ff + u_fb

Feedforward: Kompensasi 80-90% disturbance
Feedback: Koreksi 10-20% residual error
```

**Kapan Efektif:**
✓ Disturbance measurable
✓ Disturbance dominan dan sering
✓ Model cukup akurat
✓ Process slow (sehingga FB lambat)

**Contoh Industri:**
- Heat exchanger: Kompensasi flow change
- Boiler: Kompensasi steam demand
- Distillation: Kompensasi feed composition

---

## SOAL 20: Gain Scheduling

### 📝 Soal

Sistem kontrol kecepatan motor memiliki karakteristik nonlinear:
- Low speed (0-30%): Ku=15, Tu=0.5s
- Mid speed (30-70%): Ku=10, Tu=0.4s  
- High speed (70-100%): Ku=6, Tu=0.3s

**Buat tabel gain scheduling untuk 3 region menggunakan ZN!**

### ✅ Jawaban

**REGION 1: Low Speed (0-30%)**

```
Ku = 15, Tu = 0.5 detik

Kp₁ = 0.6 × Ku = 0.6 × 15 = 9
Ti₁ = Tu / 2 = 0.5 / 2 = 0.25 detik
Ki₁ = Kp₁ / Ti₁ = 9 / 0.25 = 36
Td₁ = Tu / 8 = 0.5 / 8 = 0.0625 detik
Kd₁ = Kp₁ × Td₁ = 9 × 0.0625 = 0.5625
```

**PID Set 1:**
- **Kp₁ = 9**
- **Ki₁ = 36**
- **Kd₁ = 0.5625**

---

**REGION 2: Mid Speed (30-70%)**

```
Ku = 10, Tu = 0.4 detik

Kp₂ = 0.6 × Ku = 0.6 × 10 = 6
Ti₂ = Tu / 2 = 0.4 / 2 = 0.2 detik
Ki₂ = Kp₂ / Ti₂ = 6 / 0.2 = 30
Td₂ = Tu / 8 = 0.4 / 8 = 0.05 detik
Kd₂ = Kp₂ × Td₂ = 6 × 0.05 = 0.3
```

**PID Set 2:**
- **Kp₂ = 6**
- **Ki₂ = 30**
- **Kd₂ = 0.3**

---

**REGION 3: High Speed (70-100%)**

```
Ku = 6, Tu = 0.3 detik

Kp₃ = 0.6 × Ku = 0.6 × 6 = 3.6
Ti₃ = Tu / 2 = 0.3 / 2 = 0.15 detik
Ki₃ = Kp₃ / Ti₃ = 3.6 / 0.15 = 24
Td₃ = Tu / 8 = 0.3 / 8 = 0.0375 detik
Kd₃ = Kp₃ × Td₃ = 3.6 × 0.0375 = 0.135
```

**PID Set 3:**
- **Kp₃ = 3.6**
- **Ki₃ = 24**
- **Kd₃ = 0.135**

---

**TABEL GAIN SCHEDULING:**

| Region | Speed Range | Kp | Ki | Kd |
|--------|-------------|----|----|-----|
| Low | 0-30% | 9 | 36 | 0.5625 |
| Mid | 30-70% | 6 | 30 | 0.3 |
| High | 70-100% | 3.6 | 24 | 0.135 |

**IMPLEMENTASI:**

```
IF (speed < 30) THEN
    Kp = 9
    Ki = 36
    Kd = 0.5625
    
ELSEIF (speed >= 30 AND speed < 70) THEN
    Kp = 6
    Ki = 30
    Kd = 0.3
    
ELSE // speed >= 70
    Kp = 3.6
    Ki = 24
    Kd = 0.135
    
ENDIF
```

**IMPLEMENTASI SMOOTH (dengan interpolasi):**

```
// Smooth transition antar region
IF (speed < 30) THEN
    Kp = 9
    Ki = 36
    Kd = 0.5625
    
ELSEIF (speed >= 30 AND speed < 32) THEN
    // Transisi low → mid
    α = (speed - 30) / 2  // 0 sampai 1
    Kp = 9×(1-α) + 6×α
    Ki = 36×(1-α) + 30×α
    Kd = 0.5625×(1-α) + 0.3×α
    
ELSEIF (speed >= 32 AND speed < 68) THEN
    Kp = 6
    Ki = 30
    Kd = 0.3
    
ELSEIF (speed >= 68 AND speed < 70) THEN
    // Transisi mid → high
    α = (speed - 68) / 2
    Kp = 6×(1-α) + 3.6×α
    Ki = 30×(1-α) + 24×α
    Kd = 0.3×(1-α) + 0.135×α
    
ELSE // speed >= 70
    Kp = 3.6
    Ki = 24
    Kd = 0.135
    
ENDIF
```

### 💡 Penjelasan

**Mengapa Gain Scheduling Diperlukan:**

Sistem motor nonlinear karena:
- Friction berubah dengan kecepatan
- Torque constant tidak konstan
- Load characteristics berbeda
- Ku menurun dari 15→10→6 menunjukkan sistem lebih stabil di high speed

**Trend Parameter:**
```
Speed naik → Ku turun → Kp turun
Kp: 9 → 6 → 3.6 (berkurang 60%)
Ki: 36 → 30 → 24 (berkurang 33%)
Kd: 0.56 → 0.3 → 0.14 (berkurang 76%)
```

**Implementasi Best Practices:**

1. **Bumpless Switching**: Gunakan interpolasi di daerah transisi
2. **Hysteresis**: Hindari chattering di boundary
3. **Rate Limiting**: Batasi kecepatan perubahan gain
4. **Monitoring**: Log kapan switch terjadi

**Alternatif: Continuous Gain Scheduling**

```
// Fungsi kontinyu berdasarkan speed
Kp(speed) = 9 - 0.054×speed
Ki(speed) = 36 - 0.12×speed
Kd(speed) = 0.5625 - 0.00425×speed

untuk 0 ≤ speed ≤ 100
```

**Aplikasi Lain Gain Scheduling:**
- Aircraft: gain berubah dengan altitude/speed
- Robot: gain berubah dengan posisi arm
- pH control: gain berubah dengan titration curve
- Compressor: gain berubah dengan operating point

---

# 📚 REFERENSI

## Buku dan Publikasi

1. **Ziegler, J. G., & Nichols, N. B. (1942)**. "Optimum settings for automatic controllers". *Transactions of the ASME*, 64(11), 759-765.

2. **Åström, K. J., & Hägglund, T. (2006)**. *Advanced PID Control*. ISA-The Instrumentation, Systems, and Automation Society.

3. **Skogestad, S. (2003)**. "Simple analytic rules for model reduction and PID controller tuning". *Journal of Process Control*, 13(4), 291-309.

4. **O'Dwyer, A. (2009)**. *Handbook of PI and PID Controller Tuning Rules*. Imperial College Press.

## Link Berguna

- [Control Tutorials for MATLAB](http://ctms.engin.umich.edu/CTMS/index.php)
- [PID Control on Wikipedia](https://en.wikipedia.org/wiki/PID_controller)
- [ISA Resources on Control](https://www.isa.org/)
- [Process Control Lectures - Brian Douglas](https://www.youtube.com/user/ControlLectures)

## Konvensi Notasi

| Symbol | Deskripsi |
|--------|-----------|
| Kp | Proportional gain |
| Ki | Integral gain |
| Kd | Derivative gain |
| Ti | Integral time |
| Td | Derivative time |
| Ku | Ultimate gain |
| Tu | Ultimate period |
| L | Delay time / Dead time |
| T | Time constant |
| e(t) | Error signal |
| u(t) | Control output |
| r(t) | Setpoint/Reference |
| y(t) | Process variable |
| Ts | Sampling time |

---

## 🤝 Kontribusi

Jika Anda menemukan kesalahan atau ingin menambahkan soal:
1. Fork repository ini
2. Buat branch baru
3. Submit pull request dengan deskripsi jelas

---

## 📝 Lisensi

Material ini dibuat untuk tujuan edukasi. Silakan digunakan dan disebarkan untuk keperluan belajar.

---

## 👨‍🏫 Tentang

Kumpulan soal ini dibuat untuk membantu mahasiswa dan praktisi memahami:
- Metode tuning Ziegler-Nichols
- Implementasi PID dalam sistem kontrol
- Problem umum dalam aplikasi PID
- Solusi praktis untuk masalah kontrol

**Topik yang Dicakup:**
✅ Metode Osilasi ZN
✅ Metode Kurva Reaksi ZN
✅ Konversi bentuk PID
✅ Fine tuning
✅ Diskretisasi
✅ Integral windup
✅ Derivative kick
✅ Noise filtering
✅ Bumpless transfer
✅ Cascade control
✅ Feedforward control
✅ Gain scheduling

---

## 📧 Kontak

Untuk pertanyaan atau diskusi lebih lanjut tentang kontroler PID, silakan buka issue di repository ini.

---

**Selamat Belajar! 🎓**

*"The best controller is the one that is properly tuned."*
