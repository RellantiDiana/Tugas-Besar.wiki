NamaKelompok
1)	PutriDelfiIstiqomah (201410370311107)
2)	Rellanti Diana Kristy (201410370311108)
3)	Flora SalfaSalsabila (201410370311124)

PREP CODE

User memulai program
a.	User melakukan Login

Jika login berhasil maka program dimulai
b.	User menginputkan Nama ruang kelas
c.	User menginputkan lokasi ruang
d.	User menginputkan Fakultas 

Analisis kondisi kelas
1.	User menginputkan panjang dan lebar ruang yang diinginkan  : Digunakan untuk Hitung Luas Ruang dan Hitung Bentuk Ruang, Bentuk ruang otomatis tampil setelah proses hitung luas selesai
2.	User menginputkan jumlah kursi :Digunakan untuk menghitung jumlah rasio luas (luasruang/jumlahkursi) pada rasio luas diberi pembatas untuk sesuai atau tidaknya yaitu dengan rasio (>=0,5) maka rasio sesuai
3.	User menginputkan jumlah pintu dan jendela :pintu dan jendela juga diberi pembatas ,batas untuk jumlah pintu (>=2), batas jumlah jendela (>=1)  jika memenuhi batas maka sesuai. 

Analisis Jumlah kondisi dan posisi sarana
•	Analisis kelistrikan
1.	User menginputkan jumlah stop kontak/steker: Jika steker>=4 maka sesuai
2.	User menginputkan kondisi stop kontak/steker : Jika steker baik =4 maka sesuai
3.	User menginptukan posisi stop kontak/steker: Jika posisi=dipojok ruang dan posisi=dekat dosen maka sesuai

•	AnalisisLCD
1.	User menginputkan jumlah kabel LCD : Jika kabel  LCD >=1 maka sesuai
2.	User menginputkan Kondisi kabel LCD
3.	User menginputkan Posisi kabel : Jika kabel LCD >= 1 maka sesuai, Jika kabel LCD =  berfungsi maka sesuai, Jika posisi = dekat dosen maka sesuai

•	Analisis Lampu
1.	User menginputkan jumlah dan kondisi lampu
2.	User menginputkan posisi lampu : Jika jumlah lampu>= 18 maka sesuai, jika kondisi baik = 18 maka sesuai, Jika posisi = atap ruangan maka sesuai

•	Analisis Kipas Angin
1.	User menginputkan jumlah dan kondisi kipas angin
2.	User menginputkan posisi kipas angin  = Jika jumlah kipas>= 2 maka sesuai, Jika kondisi baik = 2 maka sesuai , Jika posisi = atap ruangan maka sesuai

•	Analisis AC
1.	User menginputkan Jumlah dan kondisi AC
2.	User menginputkan Posisi AC : Jika jumlah AC >= 1 maka sesuai, Jika kondisi baik maka sesuai, Jika posisi = dibelakang/samping maka sesuai

•	Analisis Internet
1.	Pilih SSID
2.	User menginputkan bandwitch = Jika SSID = UMM Hotspot maka sesuai, Jika bisa login maka sesuai

•	Analisis CCTV
1.	User menginputkan jumlah dan kondisi CCTV
2.	User menginputkan posisi CCTV = Jika CCTV = 2 maka sesuai, Jika kondisi baik = 2 maka sesuai, Jika posisi = depan dan posisi = belakang maka sesuai

Analisis Lingkungan ruang kelas
1.	User  menginputkan kondisi Lantai
2.	User  menginputkan kondisi Dinding
3.	User  menginputkan kondisi Atap
4.	User  menginputkan kondisi Pintu
5.	User  menginputkan kondisi Jendela

Analisis Kebersihan ruang kelas
1.	User  menginputkan sirkulasi udara : jika sirkulasi lancar sesuai
2.	User  menginputkan nilai pencahayaan : jika 250>=cahaya<=350 maka sesuai
3.	User  menginputkan kelembapan (%) : jika 70>=lembab<=80 maka sesuai
4.	User  menginputkan suhu (celcius): jika 25>=lembab<=35 maka sesuai

Analisis Kenyamanan Ruang kelas
1.	User  menginputkan kebisingan : jika tidak bising sesuai
2.	User  menginputkan bau : jika tidak bau maka sesuai
3.	User  menginputkan kebocoran : jika tidak bocor sesuai
4.	User  menginputkan kerusakan: jika tidak rusak sesuai
5.	User  menginputkan keausan : jika tidak aus sesuai

Analisis keamanan
1.	User  menginputkan kekokohan :jika kokoh sesuai
2.	User  menginputkan kunci pintu dan jendela : jika ada sesuai
3.	User  menginputkan bahaya : jika aman sesuai

User menyelesaikan proses
1.	Data akan terlebih dahulu masuk kedalam database
2.	Menampilkan pilihan insert update dan delete
3.	Update untuk menyimpan data yang sudah kita inputkan
4.	Insert untuk menambah data pada database
5.	Delete untuk menghapus data kita
6.	Menampilkan hasil analisis
7.	program akan berakhir


	

TEST CODE

Class input
1)	Mendeklarasikan variable
Tipe data String lokasi ruang, fakultas/prodi, kondisi, posisi stop kontak, kondisi kabel, posisi kabel, kondisi lampu, posisi lampu, kondisi kipas angin, kondisi AC, posisi AC, pilih SSID, kondisi CCTV, posisi CCTV, kondisi lantai, kondisi dinding, kondisi atap, kondisi pintu, kondisi jendela, input sirkulasi udara, input kebisingan, input bau, input kebocaran, input kerusakan, input keausan, input kekokohan, input kunci pintu dan jendela, input bahaya
Tipe data Int : panjang,lebar, Jumlah kursi, jumlah pintu, jumlah jendela,jumlah stop kontak,jumlah lcd,jumlah kabel ,jumlah lampu, jumlah kipas angin, jumlah AC ,input bandwidth ,jumlah CCTV, input pencahayaan,input kelembapan,input suhu,
2)	Membuat getter and setter untuk variable diatas
3)	Membuat method abstract cetak

Class Control Input
1)	method analisis inputan 
2)	member tubuh pada method implement interfes
3)	method cetak data

 Class TestInput
1)	main (memanggil method dalam class ControlInput)





Test Code
Class Ruangkelas
1)	Mendeklarasikan variable
Tipe data String lokasiruang, fakultas/prodi, kondisi, posisistopkontak, kondidikabel, posisikabel, kondisilampu, posisilampu, kondisikipasangin, kondisiAC, posisiAC, pilihSSID, kondisiCCTV, posisiCCTV, kondisilantai, kondisidinding, kondisiatap, kondisipintu, kondisijendela, inputsirkulasiudara, inputkebisingan, inputbau, inputkebocaran, inputkerusakan, inputkeausan, inputkekokohan, inputkuncipintudanjendela, inputbahaya
Tipe data Int : panjang,lebar, Jumlahkursi, jumlahpintu, jumlahjendela,jumlah stopkontak,jumlahlcd,jumlahkabel,jumlahlampu,jumlahkipasangin,jumlahAC,inputbandwidth,jumlahCCTV,inputpencahayaan,inputkelembapan,inputsuhu,
2)	Getter and setter untuk variable diatas
3)	Membuat abstract class cetak data

Class Input
1)	Menginputkan panjang,lebar,jumlahkursi,  jumlahpintu,jumlahjendela, jumlahkabellcd, jumlahstopkontak, jumlahlampu, jumlahkipasangin, jumlahAC, bandwidth, jumlahCCTV.
2)	Memberi perlakuan pada abstract method 

Class ControlInput
1)	Memproses inputan data 
2)	Menganalisis kondisi ruang kelas, jumlah,kondisi,posisi sarana, lingkungan ruang kelas, kebersihan ruang kelas, keamanan ruang kelas
3)	Method Cetak data (extends Ruang kelas)

 Class TestInput
1)	Memanggil method pada class input
2)	Memanggil method pada class control input

Class operasi database
1)	Menangkap inputan dari user
2)	Menyimpan inputan tersebut
	Class gui
1)	Memeberi aksi pada setiap tombol

