# Mekanika

## Kinematika Partikel

(Gerak)

### GLB

Gerak Lurus Beraturan. <mark>Kecepatan</mark> ($\overline{v}$) pada GLB bersifat <mark>konstan</mark>

$$
v = s/t
$$

<p align= "center"> atau </p>

$$
v = \frac{x-x_0}{t-t_0}
$$

$v =$ kecepatan $(m/s)$

$(x-x_0) = s =$ perpindahan $(m)$

$t =$ waktu $(s)$

---

### GLBB

Gerak Lurus Berubah Beraturan. <mark>Pembeda</mark> paling utama antara GLB dan GLBB adalah adanya percepatan ($\overline{a}$) yang menyebabkan nilai <mark>kecepatan</mark> ($\overline{v}$) <mark>tidak lagi konstan</mark>. Untuk menghitung percepatan kita bisa menggunakan persamaan berikut:

$$
\overline{a} = \frac{\Delta \overline{v}}{\Delta t}
$$

<br>

Selain itu, terdapat juga 3 persamaan utama pada GLBB:

$$
\overline{v} = \overline{v_0} + a . t
$$

$$
s = \overline{v_0}.t + \frac{1}{2}.a.t^2
$$

$$
\overline{v}^2 = \overline{v_0}^2 + 2a.s
$$

$\overline{a}$ = percepatan ($m/s^2$)

$\overline{v_0}$ = Kecepatan awal ($m/s$)

---

### Gerak Jatuh Bebas

satu-satunya perbedaan antara Gerak Lurus dan Gerak Jatuh adalah <mark>percepatan</mark> yang dialami (yg dipake dirumus); <mark>gravitasi</mark> digunakan sebagai <mark>pengganti percepatan</mark>. Dengan nilai gravitasi,

$g = 10 m/s^2$ atau $g = 9.8 m/s^2$

nilai gravitasi yg digunakan tergantung <mark>keterangan pada soal</mark>. Kalau gak ada di soal, idk, use 10 I guess 🤷‍♂

---

### GLBTB

Gerak Lurus Berubah Tidak Beraturan.

GLBTB sama dengan GLBB, hanya saja percepatannya dinyatakan dengan sebuah persamaan (biasanya persamaan waktu), yang dengannya kita bisa memperoleh persamaan kecepatan dengan <mark>mengintegralkan</mark> persamaan percepatan tadi.

Contoh:

Percepatan sebuah benda yang bergerak sepanjang sumbu $x$ dinyatakan oleh $a = 4 - t$ $m/dt^2$, dengan $t$ dinyatakan dalam detik. Bila pada $t =$ 3 detik, $v = 2$ $m/dt$ dan posisinya di $x = 9$ meter, maka tentukan

a. Kecepatan dan posisi pada saat awal.

<mark>pada saat awal</mark> berarti $t = 0$, sehingga $v$ pada saat awal adalah $v_0$ dan posisi pada saat awal adalah $x_0$.

Untuk mencari $v_0$ atau $v_{awal}$ dan $x_0$ atau $x_{awal}$, kita bisa menggunakan cara ini:

$a = 4-t$

$a = \frac{dv}{dt} = 4-t$

$\int dv = \int (4-t) dt$

$v = 4t - \frac{1}{2}t^2 + k$

saat $(t = 3) \to 2 = 4.(3) - \frac{1}{2} (3)^2 + k$
$k = -5.5$

$(t = 0) \to v_0 = 4.(0) - \frac{1}{2} (0)^2 + (-5.5)$

        $v_0 = -5.5$

<br>

Untuk mencari posisi awal, kita perlu mencari persamaannya terlebih dahulu. Untuk itu, kita bisa menggunakan persamaan kecepatan yang sudah didapatkan sebelumnya:

$v = \frac{dx}{dt} = 4t - \frac{1}{2}t^2 - 5.5$

$\int dx = \int (4t - \frac{1}{2}t^2 - 5.5) dt$

$x = - \frac{t^3}{6} + 2t^2 - 5.5 t + C$

Selanjutnya, kita perlu mencari nilai dari $C$

($t = 3$) dan ($x = 9$) $\to (9) = - \frac{(3)^3}{6} + 2(3)^2 - 5.5 (3) + C$

$C = 12$

Sekarang, barulah kita bisa mencari nilai dari $x_0$

$x_0 = - \frac{(0)^3}{6} + 2(0)^2 - 5.5 (0) + 12$

$x_0 = 12$

b. Posisi benda pada saat percepatannya nol.

c. Posisi benda pada saat kecepatannya nol.

---

### Gerak Peluru (parabola)

Kita bisa menghitung kecepatan awal ($v_0$) dengan

$$
\overline{v_0} = v_{ox} . cos\theta + v_{oy} . sin\theta
$$

Kecepatan pada sumbu x ($v_x$) bersifat <mark>konstan</mark> sementara $v_y$ memiliki sifat <mark>tidak konstan</mark> dengan menggunakan percepatan yang dipengaruhi oleh gravitasi.

---

### Gerak Melingkar

$$
T = \frac{t}{n}
$$

$T =$ Periode $(s)$

$t =$ durasi berputar $(s)$

$n =$ banyak putaran

$$
f = \frac{n}{T}
$$

$f =$ frekuensi ($Hz$)

1 putaran =
$2\pi . rad$ (radian)

1 rpm (rotasi per menit) = $\pi / 15$.

---

#### Kecepatan dan Percepatan Gerak Melingkar

<br>

<div align="center">
<img align="center" width="400" height="220" alt="2 roda sepusat" src="https://i.sstatic.net/8AcP0.png" />
</div>

##### Kecepatan Sudut

Untuk menghitung kecepatan sudut atau omega ($\omega$), kita bisa menggunakan persamaan berikut ini:

$$
\omega = \frac{v}{r}
$$

$\omega =$ kecepatan sudut ($rad/s$)

$v =$ Kecepatan linear ($m/s$)

$r =$ Jari" lintasan ($m$)

$$
\omega = 2\pi . f
$$

<p align= "center"> atau </p>

$$
\omega = \frac{2\pi}{T}
$$

##### Roda Sepusat, Bersinggungan, dan Terhubung Tali

Bila 2 buah roda (A dan B) sepusat,

<div align="center">
<img align="center" width="220" height="220" alt="2 roda sepusat" src="..." />
</div>

maka,

$$
\omega_A = \omega_B
$$

<br>

Sedangkan bila bersinggungan,

<div align="center">
<img align="center" width="230" height="220" alt="2 roda bersinggungan" src="https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fi.stack.imgur.com%2Fq2kQ8.png&f=1&nofb=1&ipt=17ec1166351ed62c07320ea3473f1bde1768c0c812fd21035c09d60d72b25142" />
</div>

maka,

$$
v_A = v_B
$$

<br>

Sedangkan untuk roda yang dihubungkan dengan tali,

<div align="center">
<img align="center" width="340" height="180" alt="ilustrasi 2 roda yang dihubungkan dengan tali" src="https://idschool.net/wp-content/uploads/2023/10/Sebuah-Gear-sepeda-digambarkan-seperti-gambar.webp" />
</div>

maka berlaku hal yang sama dengan roda bersinggungan,

$$
v_A = v_B
$$

---

##### Percepatan Sentripetal

Percepatan sentripetal atau percepatan sudut dapat dihitung dengan

$$
a_s = \frac{v^2}{r}
$$

$a_s =$ Percepatan sentripetal ($m/s^2$)

##### Gaya Sentripetal

Percepatan sentripetal ($a_s$) menyebabkan timbulnya gaya sentripetal ($F_s$) yang juga mengarah ke pusat titik lintasan. Gaya sentripetal harus ada agar objek tetap bergerak dalam lintasannya ([lingkaran](https://www.studiobelajar.com/persamaan-lingkaran/)).

<div align="center">
<img align="center" width="220" height="220" alt="Gaya Sentripetal" src="https://github.com/user-attachments/assets/4fe98f0e-b68a-4a49-8a68-811f01aeacf3" />
</div>
<br>

$$
\Sigma F_s = m \cdot a_s = m \cdot \omega^2 \cdot r = m \frac{v^2}{r}
$$

$\Sigma F_s =$ Resultan/Total Gaya Sentripetal ($N$)

## Dinamika Partikel

(Gerak + Penyebabnya)

### Hukum Newton

#### I. Inersia

$$
\Sigma F = 0
$$

dengan $v$ bernilai <mark>konstan</mark>, benda akan diam ditempat atau bergerak dengan kecepatan kosntan (GLB).

#### II. Akselerasi

$$
a = \frac{\Sigma F}{m}
$$

Percepatan <mark>berbanding lurus</mark> dengan resultan <mark>gaya</mark>, serta <mark>berbanding terbalik</mark> dengan <mark>massa</mark>. Bila pada hukum pertama benda berada pada kondisi inersia atau tidak adanya gaya yang mempengaruhi pergerakan atau diamnya benda, maka hukum kedua memasukkan faktor pengaruh gaya dari luar terhadap benda.

#### III. Aksi-Reaksi

Setiap ada gaya aksi, maka akan ada gaya reaksi yang memiliki arah <mark>berlawan</mark>.

$$
F_{aksi} = - F_{reaksi}
$$

---

### Gaya

#### Gaya Gravitasi + Berat

$$
F_g = G \frac{m_1.m_2}{r^2}
$$

$F_g =$ Gaya gravitasi

$G =$ Konstanta gravitasi $6.6732 \times 10^{11}$ ($Nm^2/kg^2$)

$m_1$ dan $m_2 =$ massa benda ($kg$)

$r =$ jarak antara pusat massa kedua benda ($m$)

---

#### Gaya Gesek

##### Statis (Diam)

$$
\mu_s = \frac{F_{k}}{N}
$$

##### Kinetis (Bergerak)

$$
\mu_k = \frac{F_{max}}{N}
$$

---

#### Gaya berat

$$
\overline{w} = m.\overline{g}
$$

$\overline{w} =$ berat ($N$)

$m =$ massa ($kg$)

#### Gaya Normal

Gaya Normal merupakan gaya <mark>penahan</mark> yang dilakukan oleh bidang, sehingga gaya normal akan <mark>selalu tegak lurus</mark> dengan bidang dan hanya ada jika benda <mark>bersentuhan langsung</mark> dengan bidang.

##### Bidang datar

$N = w$

##### Bidang miring

$N = w . cos \theta$

##### Terdapat gaya vertikal lain

$N = w - F_v$

$F_v =$ gaya vertikal, keatas (+), kebawah (-)

---

#### Gaya Tegang Tali

Gaya tegangan tali adalah gaya yang terjadi pada tali atau kabel ketika tali tersebut ditarik atau diberi beban. Gaya ini berfungsi untuk mentransfer gaya dari satu objek ke objek lainnya melalui tali. Gaya tegangan tali akan memiliki cara penghitungan yang berbeda tergantung dengan kondisinya:

##### Digantung dengan tali (statis)

Ketika sebuah benda dihubungkan dengan tali kemudian digantung, maka pada benda tersebut bekerja dua gaya, yaitu gaya tegangan tali ($T$) dan gaya berat ($w$). Karena benda diam, maka berlaku Hukum I Newton:

$\Sigma F_y = 0$

$T - w = 0$

$T = w$

$T = m.g$

##### Dihubungkan tali pada katrol

---

#### Gaya Pegas

<div align="center">
<img align="center" width="220" height="220" alt="Ilustrasi Pegas" src="..." />
</div>

$$
F_p = -k . \Delta x
$$

$k =$ Konstanta Pegas ($N/m$)

$\Delta x =$ Perbahan jarak ($m$)

---

#### Gaya Apung

---

### Dinamika Fluida

<mark>Fluida</mark> adalah zat alir yang sifatnya mengisi ruang sesuai bentuk ruang tersebut. Contohnya zat cair dan gas. Massa jenis atau kerapatan massa (rho) suatu zat bisa dihitung dengan persamaan berikut:

$$
\rho = \frac{m}{V}
$$

$\rho =$ massa jenis ($kg/m^3$)

$m =$ massa ($kg$)

$V =$ volume ($m^3$)

---

### Persamaan Kontuinitas
