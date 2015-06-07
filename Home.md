Prepcode
Kelas Login2 (kelas1)

private String username
private String password
Deklerasi method public boolean masuk (String username, String password)  

Kelas Induk Ruang Kelas (2)

private int panjangKelas;
private int lebarKelas;
private int jumlahKursi; 
private int jumlahPintu;
private int jumlahJendela;
Set get instance variable
Deklerasi method public class IndukRuangKelas ()
Deklerasi Method public void input()
Deklerasi Method public void view()
Deklerasi Method public void analisis()
Deklerasi Method public void save()
Deklerasi Method public void read()

Kelas Kondisi Ruang Kelas (3)

String namafile;
private int panjangKelas;
private int lebarKelas;
private int jumlahKursi; 
private int jumlahPintu;
private int jumlahJendela;
Set get instance variable
Deklerasi Method public void input()
Deklerasi Method public void view()
Deklerasi Method public void analisis()
Deklerasi Method public void save()
Deklerasi Method public void read()

Kelas Jumlah Kondisi Sarana (4)

Deklarasi Method Void analisisJumlah();
Deklarasi Method void analisisKondisi();
Deklarasi Method void  analisisPosisi();
Deklerasi Method void tampil();
Deklerasi Method void save();
Deklerasi Method void  read()


Kelas StopKontak(5)

String namafile stopkontak;
private int jumlah;
private String kondisi;
private String posisi;
Set get instance variable
Deklerasi Method public void analisisJumlah() (Override)
Deklerasi Method public void analisisKondisi() (Override)
Deklerasi Method public void  analisisPosisi() (Override)
Deklerasi Method public void tampil() (Override)
Deklerasi Method public void save()
Deklerasi Method public void read()


Kelas KabelLCD(6)

String namafile kabel LCD;
private int jumlah;
private String kondisi;
private String posisi;
Set get instance variable
Deklerasi Method public int analisisJumlah() (Override)
Deklerasi Method public int analisisKondisi() (Override)
Deklerasi Method public int analisisPosisi() (Override)
Deklerasi Method public void tampil() (Override)
Deklerasi Method public void save()
Deklerasi Method public void read()


Kelas Lampu(7)

String namafile lampu;
private int jumlah;
private String kondisi;
private String posisi;
Set get instance variable
Deklerasi Method public int analisisJumlah() (Override)
Deklerasi Method public int analisisKondisi() (Override)
Deklerasi Method public int analisisPosisi() (Override)
Deklerasi Method public void tampil() (Override)
Deklerasi Method public void save()
Deklerasi Method public void read()





Kelas KipasAngin(8)

String namafile Kipas Angin;
private int jumlah;
private String kondisi;
private String posisi;
Set get instance variable
Deklerasi Method public int analisisJumlah() (Override)
Deklerasi Method public int analisisKondisi() (Override)
Deklerasi Method public int analisisPosisi() (Override)
Deklerasi Method public void tampil() (Override)
Deklerasi Method public void save()
Deklerasi Method public void read()


Kelas AC(9)

String namafile AC;
private int jumlah;
private String kondisi;
private String posisi;
Set get instance variable
Deklerasi Method public int analisisJumlah() (Override)
Deklerasi Method public int analisisKondisi() (Override)
Deklerasi Method public int analisisPosisi() (Override)
Deklerasi Method public void tampil() (Override)
Deklerasi Method public void save()
Deklerasi Method public void read()

Kelas CCTV(10)

String namafile CCTV;
private int jumlah;
private String kondisi;
private String posisi;
Set get instance variable
Deklerasi Method public int analisisJumlah() (Override)
Deklerasi Method public int analisisKondisi() (Override)
Deklerasi Method public int analisisPosisi() (Override)
Deklerasi Method public void tampil() (Override)
Deklerasi Method public void save()
Deklerasi Method public void read()






Kelas RuangKelas3(11)

Deklerasi Method abstract void input();
Deklerasi Method abstract void view();
Deklerasi Method abstract void analisis();
Deklerasi Method abstract void save();
Deklerasi Method abstract void read();


Kelas LIngkungan Ruang Kelas (12)

String namafile = "LingkunganKelas
private String lantai;
private String dinding;
private String atap;
private String pintu;
private String jendela;
Set get instance variable
Deklerasi Method void input() (Override)
Deklerasi  Method void view() (Override)
Deklerasi Method Void Analisis() (Override)
Deklerasi Method void save() (Override)
Deklerassi Method  void read() (Override)


Kelas Kenyamanan Ruang Kelas (13)

String namafile KenyamananKelas
private String kebisingan;
private String bau;
private String kebocoran;
private String kerusakan;
private String keausan;
Set get instance variable
Deklerasi Method void input() (Override)
Deklerasi  Method void view() (Override)
Deklerasi Method Void Analisis() (Override)
Deklerasi Method void save() (Override)
Deklerassi Method  void read() (Override)









Kelas Kebersihan Ruang Kelas (14)

String namafile KebersihanKelas
private String sirkulasiUdara;
private int nilaiPencahayaan;
private int kelembapan;
private int suhu;
Deklerasi Method void input() (Override)
Deklerasi  Method void view() (Override)
Deklerasi Method Void Analisis() (Override)
Deklerasi Method void save() (Override)
Deklerassi Method  void read() (Override)


Kelas Keamanan Ruang Kelas (15)

String namafile KeamananKelas
private String kekokohan;
private String kunciPintu;
private String kunciJendela;
private String bahaya;
Deklerasi Method void input() (Override)
Deklerasi  Method void view() (Override)
Deklerasi Method Void Analisis() (Override)
Deklerasi Method void save() (Override)
Deklerassi Method  void read() (Override)

TEST CODE

CLASS login2(Kelas 1)
If  ( username & Password sesuai){
	Berhasil login
}
Else{
Tidak masuk
}

CLASS IndukRuangKelas(Kelas 2)
Method void input(){
Menginputkan data dan masuk ke variable namaRuangan dan lokasiRuang}

Method void view(){
Menampilkan data yang masuk ke variable namaRuangan dan lokasiRuang}

Method Void Analisis(){
Menyelksi Kondisi Apabila argument sesuai maka menampilkan “sesuai”}

Method void save{
Menyimpan data ke identitaskelas.txt}

Method void read(){
Membaca data yang tersimpan di identitaskelas.txt}



Class  KondisiRuangKelas(Kelas 3)
Method void input(){
Menginputkan data dan masuk ke variable namaRuangan dan lokasiRuang}

Method void view(){
Menampilkan data yang masuk ke variable namaRuangan dan lokasiRuang}

Method Void Analisis(){
Menyelksi Kondisi Apabila argument sesuai maka menampilkan “sesuai”}

Method void save{
Menyimpan data ke Kondisikelas.txt}

Method void read(){
Membaca data yang tersimpan di kondisikelas.txt}

Class JumlahKondisiSarana(kelas 4 class induk interface)

Method void AnalisisJumlah(){
Menyeleksi apabila  jumlah sesuai}
Method  Void AnalisisKondisi(){
Menyeleksi apabila  Kondisi Sesuai}

Method void AnlisisPosisi(){
Menyeleksi Apabila Posisi Sesuai}

Method Void Tampil() {
Menampilkan hasil Dari inputan}

Method Void Save(){
Menyimpan data }

Method void (){
Membaca data yang }


Class StopKontak (kelas 5)

Method void AnalisisJumlah(){
Menyeleksi apabila  jumlah sesuai}
Method  Void AnalisisKondisi(){
Menyeleksi apabila  Kondisi Sesuai}

Method void AnlisisPosisi(){
Menyeleksi Apabila Posisi Sesuai}

Method Void Tampil() {
Menampilkan hasil Dari inputan}

Method Void Save(){
Menyimpan data ke StopKontak.txt}

Method void (){
Membaca data yang tersimpan di StopKontak.txt}

Class KabelLCD(kelas6)

Method void AnalisisJumlah(){
Menyeleksi apabila  jumlah sesuai}
Method  Void AnalisisKondisi(){
Menyeleksi apabila  Kondisi Sesuai}

Method void AnlisisPosisi(){
Menyeleksi Apabila Posisi Sesuai}

Method Void Tampil() {
Menampilkan hasil Dari inputan}

Method Void Save(){
Menyimpan data ke KabelLCD.txt}

Method void (){
Membaca data yang tersimpan di KabelLCD.txt}




Class Lampu(kelas7)

Method void AnalisisJumlah(){
Menyeleksi apabila  jumlah sesuai}
Method  Void AnalisisKondisi(){
Menyeleksi apabila  Kondisi Sesuai}

Method void AnlisisPosisi(){
Menyeleksi Apabila Posisi Sesuai}

Method Void Tampil() {
Menampilkan hasil Dari inputan}

Method Void Save(){
Menyimpan data ke Lampu.txt}

Method void (){
Membaca data yang tersimpan di Lampu.txt}


Class KipasAngin(kelas8)

Method void AnalisisJumlah(){
Menyeleksi apabila  jumlah sesuai}
Method  Void AnalisisKondisi(){
Menyeleksi apabila  Kondisi Sesuai}

Method void AnlisisPosisi(){
Menyeleksi Apabila Posisi Sesuai}

Method Void Tampil() {
Menampilkan hasil Dari inputan}

Method Void Save(){
Menyimpan data ke KipasAngin.txt}

Method void (){
Membaca data yang tersimpan diKipasAngin.txt}

Class AC(kelas9)

Method void AnalisisJumlah(){
Menyeleksi apabila  jumlah sesuai}
Method  Void AnalisisKondisi(){
Menyeleksi apabila  Kondisi Sesuai}

Method void AnlisisPosisi(){
Menyeleksi Apabila Posisi Sesuai}

Method Void Tampil() {
Menampilkan hasil Dari inputan}

Method Void Save(){
Menyimpan data ke AC.txt}

Method void (){
Membaca data yang tersimpan diAC.txt}

Class CCTV (kelas10)

Method void AnalisisJumlah(){
Menyeleksi apabila  jumlah sesuai}
Method  Void AnalisisKondisi(){
Menyeleksi apabila  Kondisi Sesuai}

Method void AnlisisPosisi(){
Menyeleksi Apabila Posisi Sesuai}

Method Void Tampil() {
Menampilkan hasil Dari inputan}

Method Void Save(){
Menyimpan data keCCTV.txt}

Method void (){
Membaca data yang tersimpan di CCTV.txt}


Kelas RuangKelas3 (kelas11)
Method void input(){
Menginputkan data dan masuk ke variable namaRuangan dan lokasiRuang}

Method void view(){
Menampilkan data yang masuk ke variable namaRuangan dan lokasiRuang}

Method Void Analisis(){
Menyelksi Kondisi Apabila argument sesuai maka menampilkan “sesuai”}
Method Void Save(){
Menyimpan data }

Method void read(){
Membaca data yang tersimpan }

Class LIngkunganRuangkelas (kelas 12)

Method void input(){
Menginputkan data dan masuk ke variable namaRuangan dan lokasiRuang}

Method void view(){
Menampilkan data yang masuk ke variable namaRuangan dan lokasiRuang}

Method Void Analisis(){
Menyelksi Kondisi Apabila argument sesuai maka menampilkan “sesuai”}

Method void save{
Menyimpan data ke LingkunganKelas.txt}

Method void read(){
Membaca data yang tersimpan di LingkunganKelas.txt}

Class KenyamananRuangKelas(kelas 13)

Method void input(){
Menginputkan data dan masuk ke variable namaRuangan dan lokasiRuang}

Method void view(){
Menampilkan data yang masuk ke variable namaRuangan dan lokasiRuang}

Method Void Analisis(){
Menyelksi Kondisi Apabila argument sesuai maka menampilkan “sesuai”}

Method void save{
Menyimpan data ke KenyamananKelas.txt}

Method void read(){
Membaca data yang tersimpan di KenyamananKelas.txt}

Class KebersihanRuangKelas (Kelas 14)

Method void input(){
Menginputkan data dan masuk ke variable namaRuangan dan lokasiRuang}

Method void view(){
Menampilkan data yang masuk ke variable namaRuangan dan lokasiRuang}

Method Void Analisis(){
Menyelksi Kondisi Apabila argument sesuai maka menampilkan “sesuai”}

Method void save{
Menyimpan data ke KebersihanKelas.txt}

Method void read(){
Membaca data yang tersimpan di KebersihanKelas.txt}

Class KemananRuangKelas(kelas 15)

Method void input(){
Menginputkan data dan masuk ke variable namaRuangan dan lokasiRuang}

Method void view(){
Menampilkan data yang masuk ke variable namaRuangan dan lokasiRuang}

Method Void Analisis(){
Menyelksi Kondisi Apabila argument sesuai maka menampilkan “sesuai”}

Method void save{
Menyimpan data ke KeamananKelas.txt}

Method void read(){
Membaca data yang tersimpan di KeamananKelas.txt}

