<div align="center">


**Software to Control the DECY13 Magnetic Field Mapping Device Based on Softmotion and Asynchronous Communication**

</div>

---

##  Deskripsi

Development of Experimental Cyclotron in Yogyakarta – 13 MeV (DECY-13) merupakan siklotron Isokronus yang dikembangkan oleh PRTA. Sistem Magnet berperan penting dalam menjaga partikel pada orbit kesetimbangan, sehingga sebaran medan magnet perlu dipetakan secara akurat untuk divalidasi dengan kurva isokronus. PRTA merancang sistem pemetaan koordinat polar dan membutuhkan perangkat lunak berbasis LabVIEW untuk mengendalikannya, guna memperoleh data sebaran medan magnet DECY-13 secara akurat.

Repository ini menjelaskan sebuah perangkat lunak berbasis **LabVIEW** yang dikembangkan untuk mengendalikan sistem pemetaan koordinat polar DECY-13, guna memperoleh data distribusi medan magnet secara akurat.

---

##  Arsitektur Sistem

### Pola & Area Pemetaan

Siklotron DECY-13 memiliki ruang vakum tertutup yang membatasi akses pengukuran, sehingga pengukuran dibagi menjadi **4 area pemetaan** yang mencakup bagian magnet *hill* dan *valley*. Perangkat pemetaan terdiri dari probe holder yang bergerak secara angular menggunakan motor stepper dan radial menggunakan motor piezo.

<div align="center">
<img width="845" height="378" alt="image" src="https://github.com/user-attachments/assets/9ea4b061-91d0-453a-8d18-4e73d73fdbb2" />

> **Gambar 1** – Perangkat, Pola dan Pembagian Area Pemetaan
</div>

---

### Diagram Blok Sistem

Sesuai kebutuhan sistem, dirancang perangkat lunak berbasis LabVIEW untuk mengendalikan sistem pemetaan DECY-13 sesuai karakteristiknya, dengan diagram blok seperti pada Gambar.

<div align="center">
<img width="780" height="241" alt="image" src="https://github.com/user-attachments/assets/6ec2d3b1-99b3-45f6-ba49-70658bf509e3" />

> **Gambar 2** – Diagram Blok Sistem Pemetaan Medan Magnet
</div>

---

##  Komponen Hardware

| No | Jenis Komponen | Keterangan |
|:---:|---|---|
| 1 | Personal Computer (PC) | Host HMI |
| 2 | NI PS-14 Power Supply | Catu daya sistem |
| 3 | Power Supply 24VDC | Catu daya perangkat eksternal |
| 4 | Driver P7000 | Pengendali motor Stepper |
| 5 | 37-pin Terminal Blok | Terminal distribusi koneksi I/O |
| 6 | Nema 23 Motor Stepper | Aktuator gerak angular |
| 7 | NI-9512 Module | Modul motion control |
| 8 | C Series Chassis | Wadah modul I/O |
| 9 | cRIO-9022 | Kontroler real-time |
| 10 | Driver PMC 1805-01 | Pengendali motor Piezo |
| 11 | Motor Piezoelectric | Aktuator gerak radial |
| 12 | NI-9870 Module | Modul komunikasi serial |
| 13 | Teslameter DTM-151 | Pengukur medan magnet |
| 14 | Hall Probe MPT-141 | Sensor medan magnet |

---

##  Pembuatan Software

<div align="center">
<img width="940" height="1106" alt="image" src="https://github.com/user-attachments/assets/4be3c702-3b49-49db-ad65-a822cbf91fbf" />

> **Gambar 3** – Flowchart Program
</div>

Program dikembangkan pada blok diagram LabVIEW dengan fitur-fitur berikut:

- ✅ Kendali motor stepper (angular)
- ✅ Kendali motor piezo (radial)
- ✅ Kendali otomatis sistem pemetaan
- ✅ Pembacaan posisi probe koordinat polar
- ✅ Reset posisi probe ke titik awal (*home*)
- ✅ Pembacaan nilai teslameter
- ✅ Akuisisi & penyimpanan data pemetaan
- ✅ Backup data otomatis
- ✅ Generate visualisasi 3D distribusi medan magnet

---

##  Human Machine Interface

HMI terbagi menjadi **4 halaman utama**:

---

### 1.  Home

<div align="center">
<img width="838" height="481" alt="image" src="https://github.com/user-attachments/assets/1b657875-0b99-4c6a-acc4-045b55993c1f" />

> **Gambar 4** – Tampilan HMI Home
</div>

Menampilkan visualisasi siklotron DECY-13 dan deskripsi singkat sistem, dilengkapi Control Panel berisi tombol start, stop, reset, save, generate 3D, dan abort.

---

### 2.  Setting Panel

<div align="center">
<img width="870" height="502" alt="image" src="https://github.com/user-attachments/assets/35ff8f23-179f-4486-b0ed-3be61422fe89" />

> **Gambar 5** – Tampilan HMI Setting Panel
</div>

Pada halaman ini terdapat instruksi untuk mengoperasikan sistem (Operating Instructions), pengaturan koneksi dengan perangkat kontrol (Connections Setting), pengaturan mode pemetaan (Mapping Mode Setting) serta input untuk nilai paramater pemetaan (Program Control). Pada Mapping Mode Setting terdapat Mapping Mode yang berfungsi untuk mengatur mode pemetaan yaitu dalam mode angular, radial, atau otomatis. juga terdapat Movement Direction yang berfungsi untuk mengatur arah pemetaan yaitu Clockwise atau Counter Colockwise. Selain itu juga terdapat Movement Mode yang berfungsi untuk mengatur mode gerak yaitu Step atau Continue. Dan juga terdapat Data Taken yang berfungsi untuk mengatur mode akuisisi data yaitu Step atau Continue.

---

### 3.  Main Panel

<div align="center">
<img width="871" height="502" alt="image" src="https://github.com/user-attachments/assets/83a33e7c-a736-4f76-951b-2a6a17f51bb2" />

> **Gambar 6** – Tampilan HMI Main Panel
</div>

Pada halaman ini berisi indikator-indikator operasi untuk memantau proses pemetaan, seperti Mapping Indicators yang menampilkan nilai aktual dari masing-masing motor dan medan magnet, Probe Position yang menampilkan posisi aktual dari probe, Program Status yang menampilkan indikator status program terkini, Data Acquistion yang menampilkan data yang telah diakuisisi, Magnetic Field Graph yang menampilkan grafik besaran medan magnet, 3D graph yang dapat menampilkan visualisasi 3D data hasil pengukuran distribusi medan magnet, serta terdapat log error untuk menampilkan masalah yang terjadi pada sistem.

---

### 4.  Help

<div align="center">
<img width="874" height="502" alt="image" src="https://github.com/user-attachments/assets/6d141173-4b4a-4a01-b6dd-e1922bc1553b" />

> **Gambar 7** – Tampilan HMI Help
</div>

Menyediakan panduan bantuan (*troubleshooting*) ketika terjadi kegagalan sistem saat beroperasi.

---

<div align="center">
<i>Dikembangkan sebagai bagian dari program pengembangan siklotron DECY-13 di Indonesia</i>
</div>
