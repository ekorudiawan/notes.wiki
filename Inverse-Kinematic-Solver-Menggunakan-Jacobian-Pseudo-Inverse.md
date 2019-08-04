Inverse Kinematic Solver Menggunakan Jacobian Pseudo Inverse
===

[f4]: http://chart.apis.google.com/chart?cht=tx&chl=m_0c^2

Tulisan ini membahas cara mencari solusi inverse kinematics pada serial manipulator menggunakan metoda Jacobian Pseudo Inverse. Sebagai contoh kasus, pada tulisan ini akan digunakan robot OpenMANIPULATOR-X dengan derajat kebebasan 4-DOF disertai satu buah gripper pada end effector robot. Ilustrasi robot OpenMANIPULATOR-X dapat dilihat pada gambar di bawah ini.

![](https://i.imgur.com/FZQruj9.jpg)

![](https://i.imgur.com/NXCBA9i.png)

Secara umum tahapan pada tulisan kali ini akan dibagi menjadi sebagai berikut:

1. Menentukan frame assignment
2. Menentukan DH-parameter
3. Mencari solusi persamaan forward kinematics
4. Menentukan jacobian matrix dari persamaan forward kinematics
5. Membuat program inverse kinematics menggunakan Python
6. Verifikasi program inverse kinematics menggunakan Gazebo

Metode Jacobian Pseudo Inverse memiliki kelebihan dan kekurangan sebagai berikut.

**Kelebihan:**
* Metode cukup simpel dan dapat diimplementasikan ke semua tipe serial manipulator robot.

**Kekurangan:**
* Untuk mendapatkan solusi inverse kinematics membutuhkan waktu karena algoritmanya bersifat iteratif.
* Solusi tidak dapat digunakan ketika konfigurasi robot arm mendekati posisi singularity. Untuk kasus ini perlu ada tambahan pengecekan kondisi singularity pada robot.

Untuk lebih memahami tulisan ini, disarankan untuk memahami konsep homogeneous transformation dan Denavit-Hartenberg convention. DH convention yang digunakan pada tulisan ini merupakan tipe **standard DH convention bukan modified DH convention**. Standard DH convention dapat dibaca pada buku Spong.

## 1. Menentukan Frame Assignment

Langkah pertama yaitu menentukan frame assignment. Penentuan frame assignment dapat mengacu ke syarat frame assigment pada DH-convention yaitu sebagai berikut.

1. Axis $Z$ harus searah dengan joint axis. Axis $Z$ pada end effector harus searah dengan axis $Z_{i-1}$ pada frame sebelumnya.
2. Axis $X$ harus tegak lurus dengan axis $Z_{i}$ dan axis $Z_{i-1}$.
3. Untuk menentukan arah axis $Y$ menggunakan hukum right hand rule, dimana arah telapak tangan adalah arah axis $Y$.
4. Axis $X$ harus berpotongan dengan axis $Z_{i-1}$. Jika kondisi ini tidak terpenuhi, maka center dari frame bisa digeser agar rule keempat bisa terpenuhi.
<!-- 5. Pada standard Denavit-Hartenberg frame $i$ terletak pada joint $i+1$  -->

**Menentukan Frame Assignment pada OpenMANIPULATOR-X**

Konfigurasi default robot manipulator adalah sebagai berikut.

<!-- Nanti disini ada gambar  -->

Jika frame assignment diterapkan pada konfigurasi default robot manipulator tersebut maka syarat keempat frame assignment tidak terpenuhi. Untuk memudahkan frame assignment maka konfigurasi default robot dirubah menjadi seperti berikut ini.

<!-- Nanti disini ada gambar  -->

Dari posisi default konfigurasi yang telah dimodifikasi tersebut dapat digambarkan konfigurasi frame assignment-nya adalah sebagai berikut.

<!-- Nanti disini ada gambar konfigurasi frame assignment -->

## 2. Menentukan DH Parameter

Langkah berikutnya adalah menentukan DH parameter dari konfigurasi frame assignment yang telah selesai dilakukan pada bagian sebelumnya. Pada tahap ini DH parameter akan dibuat dalam bentuk tabel sebagai berikut.

| $i$ | $\theta$ | $\alpha$ | $a$ | $d$ |
|-----|----------|----------|-----|-----|
| 1   |          |          |     |     |
| 2   |          |          |     |     |
| 3   |          |          |     |     |

Dimana jumlah baris pada tabel tersebut adalah jumlah frame - 1.

Penjelasan parameter:

* $\theta$ : Rotasi pada melalui axis $Z_{i-1}$ yang membuat axis $X_{i-1}$ searah dengan axis $X_{i}$.
* $\alpha$ : Rotasi pada axis $X_{i}$ yang membuat $Z_{i-1}$ searah dengan $Z_{i}$. Perlu diperhatikan bahwa frame yang akan dirotasi adalah frame $i-1$ melalui axis $X_{i}$.
* $a$ : Jarak titik centre frame $i-1$ dengan titik center pada frame $i$, diukur melalui sumbu $X_{i}$.
* $d$ : Jarak titik centre frame $i-1$ dengan titik center pada frame $i$, diukur melalui sumbu $Z_{i-1}$.

**DH Parameter pada Robot OpenMANIPULATOR-X**

| $i$ | $\theta$      | $\alpha$ | $a$         | $d$        |
|-----|---------------|----------|-------------|------------|
| 1   | $\theta1$+180 | 90       | 0           | l1 (77 mm) |
| 2   | $\theta2$+90  | 0        | l2 (130 mm) | 0          |
| 3   | $\theta3$+90  | 0        | l3 (124 mm) | 0          |
| 4   | $\theta4$     | 0        | l4 (126 mm) | 0          |

## 3. Mencari Solusi Persamaan Forward Kinematics

Solusi persamaan forward kinematics dapat dicari secara symbolic menggunakan Python dan SymPy. 

**Menentukan DH Matrix**

Dari DH parameter yang telah diperoleh dari langkah sebelumnya dapat dikonversi menjadi DH matrix yang merepresentasikan homogeneous transformation dari frame ke frame.

Adapun DH matrix yang diperoleh dari DH parameter tersebut adalah sebagai berikut:

1. Tranformasi dari frame 0 ke frame 1

$$ ^{0}T_{1} = \left[\begin{matrix}- \cos{\left (\theta_{1} \right )} & 0 & - \sin{\left (\theta_{1} \right )} & 0\\- \sin{\left (\theta_{1} \right )} & 0 & \cos{\left (\theta_{1} \right )} & 0\\0 & 1 & 0 & l_{1}\\0 & 0 & 0 & 1\end{matrix}\right] $$

2. Tranformasi dari frame 1 ke frame 2

$$ ^{1}T_{2} = \left[\begin{matrix}- \sin{\left (\theta_{2} \right )} & - \cos{\left (\theta_{2} \right )} & 0 & - l_{2} \sin{\left (\theta_{2} \right )}\\\cos{\left (\theta_{2} \right )} & - \sin{\left (\theta_{2} \right )} & 0 & l_{2} \cos{\left (\theta_{2} \right )}\\0 & 0 & 1 & 0\\0 & 0 & 0 & 1\end{matrix}\right] $$

3. Tranformasi dari frame 2 ke frame 3

$$ ^{2}T_{3} \left[\begin{matrix}- \sin{\left (\theta_{3} \right )} & - \cos{\left (\theta_{3} \right )} & 0 & - l_{3} \sin{\left (\theta_{3} \right )}\\\cos{\left (\theta_{3} \right )} & - \sin{\left (\theta_{3} \right )} & 0 & l_{3} \cos{\left (\theta_{3} \right )}\\0 & 0 & 1 & 0\\0 & 0 & 0 & 1\end{matrix}\right] $$

4. Tranformasi dari frame 3 ke frame 4

$$ ^{3}T_{4} = \left[\begin{matrix}\cos{\left (\theta_{4} \right )} & - \sin{\left (\theta_{4} \right )} & 0 & l_{4} \cos{\left (\theta_{4} \right )}\\\sin{\left (\theta_{4} \right )} & \cos{\left (\theta_{4} \right )} & 0 & l_{4} \sin{\left (\theta_{4} \right )}\\0 & 0 & 1 & 0\\0 & 0 & 0 & 1\end{matrix}\right] $$

**Persamaan Forward Kinematics**

Persamaan forward kinematics dari frame 0 ke frame 4 dapat diperoleh dengan melakukan dot multiply pada transformation matrix tersebut.

$$ ^{0}T_{4} = ^{0}T_{1} * ^{1}T_{2} * ^{2}T_{3} * ^{3}T_{4} $$

Sehingga diperoleh persamaan transformasi dari frame 0 ke frame 4 adalah sebagai berikut.

$$ ^{0}T_{4} = \left[\begin{matrix}\cos{\left (\theta_{1} \right )} \cos{\left (\theta_{2} + \theta_{3} + \theta_{4} \right )} & - \sin{\left (\theta_{2} + \theta_{3} + \theta_{4} \right )} \cos{\left (\theta_{1} \right )} & - \sin{\left (\theta_{1} \right )} & \left(l_{2} \sin{\left (\theta_{2} \right )} + l_{3} \cos{\left (\theta_{2} + \theta_{3} \right )} + l_{4} \cos{\left (\theta_{2} + \theta_{3} + \theta_{4} \right )}\right) \cos{\left (\theta_{1} \right )}\\\sin{\left (\theta_{1} \right )} \cos{\left (\theta_{2} + \theta_{3} + \theta_{4} \right )} & - \sin{\left (\theta_{1} \right )} \sin{\left (\theta_{2} + \theta_{3} + \theta_{4} \right )} & \cos{\left (\theta_{1} \right )} & \left(l_{2} \sin{\left (\theta_{2} \right )} + l_{3} \cos{\left (\theta_{2} + \theta_{3} \right )} + l_{4} \cos{\left (\theta_{2} + \theta_{3} + \theta_{4} \right )}\right) \sin{\left (\theta_{1} \right )}\\- \sin{\left (\theta_{2} + \theta_{3} + \theta_{4} \right )} & - \cos{\left (\theta_{2} + \theta_{3} + \theta_{4} \right )} & 0 & l_{1} + l_{2} \cos{\left (\theta_{2} \right )} - l_{3} \sin{\left (\theta_{2} + \theta_{3} \right )} - l_{4} \sin{\left (\theta_{2} + \theta_{3} + \theta_{4} \right )}\\0 & 0 & 0 & 1\end{matrix}\right] $$