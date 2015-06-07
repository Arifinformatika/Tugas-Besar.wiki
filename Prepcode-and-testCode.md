<html>
<head>prepcode</head>
<body>
<h1>Prepcode</h1>
<p align="justify"> 
Abstract RuangKelas:<br>
Pendeklarasian String nama ruang<br>
Pendekarasian String lokasi ruang<br>
Pendeklarasian String program studi<br>
Pendeklarasian Int panjang ruang<br>
Pendeklarasian lnt lebar ruang<br>
Pendeklarasian int jumlah kursi<br>
Pendeklarasian int jumlah pintu<br>
Pendeklarasian int jumlah stop kontak<br>
Pendeklarasian String stop kontak<br>
Pendeklarasian int jumlah kabel LCD<br>
Pendeklarasian String kondisi kabel LCD<br>
Pendeklarasian String posisi kabel LCD<br>
Pendeklarasian int jumlah lampu<br>
Pendeklarasian String kondisi lampu<br>
Pendeklarasian String posisi lampu<br>
Pendeklarasian jumlah kipas angin<br>
Pendeklarasian String kondisi kipas angin<br>
Pendeklarasian String posisi kipas angin<br>
Pendeklarasian int jumlah AC<br>
Pendeklarasian String kondisi AC<br>
Pendeklarasian String posisi AC<br>
Pendeklarasian String SSID<br>
Pendeklarasian String bandwidt<br>h
Pendeklarasian int jumlah CCTV<br>
Pendeklarasian String kondisi CCTV<br>
Pendeklarasian String posisi CCTV<br>
Pendeklarasian Strig kondisi lantai<br>
Pendeklarasian String kondisi dinding<br>
Pendeklarasian String kondisi atap<br>
Pendeklarasian String kondisi pintu<br>
Pendeklarasian String kondisi jendela<br>
Pendeklarasian int sirkulasi udara<br>
Pendeklarasian int nilai pencahayaan<br>
Pendeklarasian int kelembapan<br>
Pendeklarasian int suhu(celcius)<br>
Pendeklarasian String  kebisingan<br>
Pendeklarasian String bau <br>
Pendeklarasian String kebocoran<br>
Pendeklarasian String kerusakan<br>
Pendeklarasian String keausan<br>
Pendeklarasian String kekokohan<br>
Pendeklarasiaan String kunci pintu<br>
Pendeklarasian String jendela<br>
Pendeklarasian String  bahaya<br>
	method RuangKelas()<br>
Pendeklarasian set int panjang ruang<br>
	Pendeklarasian  getpanjang<br>
<br>
Abstract method Kondisi()<br>
Abstract method jmlhkondisiposisi()<br>
Abstract method lingkungan()<br>
Abstract method kebersihan()<br>
Abstract method kenyamanan()<br>
Abstract method keamanan()<br>
<br>
Inventaris extends RuangKelas:<br>
Membuat Scanner untuk menginputkan data.<br>
Overrride method abstract yang ada di RuangKelas.<br>

Analysis extends:<br>
Membuat object untuk mengambil data inputan yang ada di class Inventaris.<br>
Membuat method untuk menghitung LuasRuang.<br>
Membuat method untuk menghitung RasioRuang.<br>
Membuat method analysis:<br>
1.	BentukRuangan.<br>
2.	AnalysisJendela.<br>
3.	Analysispintu.<br>
4.	AnalysisKelistrikan<br>
5.	AnalysisLCD<br>
6.	AnalysisLampu<br>
7.	Analysiskipas<br>
8.	Analysisinternet<br>
9.	AnalysisCCTV<br>
10.	AnalysisLingkugan.<br>
11.	AnalysisSirkulasiUdara<br>
12.	AnalysisPencahayaan<br>
13.	AnalysisKelembapan<br>
14.	AnalysisSuhu<br>
15.	AnalysisKebisingan<br>
16.	AnalysisBau<br>
17.	AnalysisKebocoran<br>
18.	Analysiskerusakan<br>
19.	Analysiskeausan<br>
20.	Analysiskekokohan<br>
21.	Analysiskuncipintu<br>
22.	Analysiskunci jendela<br>
23.	Analysiskeamanan<br>
<br>
Interface Kesesusain:<br>
Membuat variabel constanta yang berupa persentase kesesuaian.<br>
•	Persentase1>=90%<br>
•	Persentase2>=70%&&<90%<br>
•	Persentase3>=55%&&<70%<br>
•	Persentase4>=30%&&<55%<br>
•	Persentase5>=0%&&<30%<br>
Membuat method perhitungan persentase keseuaian dan Kelayakan ruangan.<br>
	<br>
Main Class:





<br>
<br>
Test Code<br>
User memasukkan password<br>
Setelah berhasil log in user memilih input ruang.<br>
Kemudian memasukkan Identitas Ruangan:R423,GKB1,psikologi,psikologi.<br>
Kemudian user menekan tombol next dan menuju tab kondisi ruang dengan menginputkan panjang, lebar, jumlah kursi dan jumlah jendela.<br>
Kemudian user menekan tombol next untuk melanjutkan mengisi jumlah,kondisi,dan posisi sarana.<br>
Pada setiap kondisi dan posisi user memilih tombol baik.<br>
Setelah selesai user kembali menekan tombol next pada aplikasi untuk melanjutkan ketab berikutnya.<br>
Di tab berikutnya yaitu lingkungan user memilih tombol bersih.<br>
Setelah selesai user menekan tombol next unutuk ke tab Kebersihan.<br>
User menekan tombol lancar dan menginputkan pencahayaan, kelembapan dan suhu.<br>
User lanjut ketab berikutnya yaitu kenyamanan dengan menekan tombol next<br>
Ditab berikutnya user memilih tombol tidak bising, tidak bau, tidak bocor, tidak rusak dan tidak aus.<br>
Setelah selesai user menekan tombol next untuk ke tab keamanan.<br>
Pada tab keamanan user menekan tombol kokoh, ada, ada dan aman.<br>
Setelah selesai user memilih simpan list inputan dan memilih lihat hasil.<br>
</body>
</html>
