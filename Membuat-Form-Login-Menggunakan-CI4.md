## Membuat Login Form Menggunakan CI4

Langkah-langkah sebagai berikut : 

1.  Download terlebih dahulu Framework CI4. Setelah selesai download Framework CI4, silahkan di cek versi PHP yang ada pada laptop. 
2.  Selanjutnya cek versi PHP yang ada pada laptop sebagai berikut.
   
    <img width="545" alt="1" src="https://user-images.githubusercontent.com/62317603/87186099-13ac2600-c315-11ea-8c25-70c0c45d3aeb.PNG">

3.  Kemudian ekstrak file framework yang sudah di download. Lalu copy ke dalam folder htdocs yang berada di dalam folder xampp seperti berikut.
    <img width="695" alt="2" src="https://user-images.githubusercontent.com/62317603/87186438-b5337780-c315-11ea-8cd4-38650672c118.PNG">

4.  Setelah itu buka cmd di dalam folder tersebut, disini sebelum membuka cmd saya mengubah nama foldernya menjadi praktikum6. Setelah muncul tampilan 
    cmd, ketik perintah cd\xampp\htdocs\praktikum6 lalu php spark serve seperti berikut.

    <img width="503" alt="3" src="https://user-images.githubusercontent.com/62317603/87186644-0e9ba680-c316-11ea-89cc-0f030d5f96cf.PNG">

5.  Pilih folder public hingga muncul tampilan seperti berikut ini :

    <img width="563" alt="5" src="https://user-images.githubusercontent.com/62317603/87186967-9a153780-c316-11ea-9a13-1b97d8c1a565.PNG">

    <img width="747" alt="6" src="https://user-images.githubusercontent.com/62317603/87187079-caf56c80-c316-11ea-8a28-74547de65d70.PNG">

6.  Setelah selesai melihat tampilan dalam framework CI4. Selanjutnya kita mempersiapkan database. Kita buat database dengan nama prak6. Kemudian kita 
    buat juga tabel dengan nama user. Input variabel apa saja yang diperlukan nanti dalam proses pembuatan login form. Disini saya menggunakan variabel 
    firstname, lastname, email(primarykey), password, date_created, date_update lalu isi seperti berikut ini :

    <img width="943" alt="7" src="https://user-images.githubusercontent.com/62317603/87188579-4821e100-c319-11ea-87d5-4ed78e841e8c.PNG">

7.  Kemudian kita isi database terlebih dahulu dengan query INSERT INTO prak.user (firstname, lastname, email, password, date_created, date_update) 
    VALUES ('nadella', 'faktaria', 'nadellafaktaria@gmail.com', '12345', '2020-07-16 08:55:43', '2020-07-10 08:55:47');. Nanti akan muncul hasilnya 
    seperti berikut ini :

    <img width="808" alt="8" src="https://user-images.githubusercontent.com/62317603/87188801-ab137800-c319-11ea-92a7-ee7a5367db60.PNG">

8.  Selanjutnya buka teks editor, disini saya menggunakan visual studio code. Kemudian buka folder praktikum6 tadi hingga muncul di bagian kiri folder 
    praktikum6 seperti berikut ini :

    <img width="894" alt="9" src="https://user-images.githubusercontent.com/62317603/87189062-2aa14700-c31a-11ea-9a91-6c23872383e8.PNG">

9.  Klik folder praktikum6 kemudian pilih folder app, pilih lagi folder Config. Lalu buka App.php hingga muncul seperti berikut ini. Jika sudah pilih 
    line 24 dan 36 lalu ubah seperti berikut :

    <img width="887" alt="10" src="https://user-images.githubusercontent.com/62317603/87189363-b4e9ab00-c31a-11ea-92a9-ca195fdc6c40.PNG">

10. Berikutnya masih di folder Config, pilih database.php . Lalu akan muncul tampilan seperti berikut ini, nah disini kita isi beberapa data username 
    = ‘root’ , database=’prak6’. Data yang kita isi yaitu username yang kita pakai root dan nama database yang telah kita buat tadi prak6. Seperti 
    berikut :

    <img width="841" alt="11" src="https://user-images.githubusercontent.com/62317603/87189708-4eb15800-c31b-11ea-9450-9b601d142c3f.PNG">

11. Setelah itu pilih file yang bernama env. Lalu rename file tersebut menjadi env.php Pada line 17 kita mengubah data menjadi CI_ENVIRONMENT = 
    development. Seperti berikut ini :

   <img width="786" alt="12" src="https://user-images.githubusercontent.com/62317603/87189862-a0f27900-c31b-11ea-8fbf-0e7dda7bdd7f.PNG">

12. Membuat folder baru di dalam folder public. Folder baru tersebut diberi nama template dimana di fodler ini nantinya akan berisi template login 
    form.

13. Setelah selesai membuat folder template, download template login form bebas. Kemudian pindahkan seluruh file ke dalam folder template, seperti 
    berikut :

    <img width="813" alt="13" src="https://user-images.githubusercontent.com/62317603/87190735-39d5c400-c31d-11ea-90e3-398e8c38e40f.PNG">

14. Kemudian pilih folder app/config/Views , setelah di dalam folder Views buatlah folder dengan nama { templates } yang dimana disini akan berisi 
    beberapa file. Setelah itu kita buat file didalam folder tersebut { content.php, footer.php, header.php, wrapper.php }. Jadi didalam folder { 
    templates } terdapat 4 file php yaitu { header, content, footer, dan wrapper }. Seperti berikut :

    <img width="680" alt="14" src="https://user-images.githubusercontent.com/62317603/87190959-ad77d100-c31d-11ea-9eb5-d7e7f86384aa.PNG">

15. Masih di dalam folder Views, kita membuat 2 file baru yaitu login.php dan register.php . Dimana code dalam file ini nantinya akan kita panggil 
    menjadi tampilan awal login form dan register.

    <img width="505" alt="15" src="https://user-images.githubusercontent.com/62317603/87191099-e748d780-c31d-11ea-8cc8-651cf0b54100.PNG">

16. Selanjutnya membuat tampilan Login Form sebagai berikut : 
    - Buka folder public/template/pages kemudian pilih { auth-login.html }, isi code ini adalah untuk tampilan login form.

     <img width="892" alt="16" src="https://user-images.githubusercontent.com/62317603/87191288-4eff2280-c31e-11ea-85ff-af2ae2f723dc.PNG">

17. Copy semua data yang ada di { auth-login.html }, kemudian paste di app/Config/Views login.php . Seperti berikut ini, lalu copy dari line 1 – 18.

    <img width="879" alt="17" src="https://user-images.githubusercontent.com/62317603/87191404-8a99ec80-c31e-11ea-9cd5-66fe1ad35de5.PNG">

18. Kemudian buka file header.php , paste code seperti berikut ini :
    
    <img width="892" alt="18" src="https://user-images.githubusercontent.com/62317603/87192680-2dec0100-c321-11ea-9c81-72ab638d2c81.PNG">

19. Lalu Copy dari line 101 -117, buka file footer dan paste codenya ke dalam file footer.php. Seperti berikut ini :

    <img width="890" alt="19" src="https://user-images.githubusercontent.com/62317603/87192750-5673fb00-c321-11ea-8596-50c97e855b26.PNG">

20. Selanjutnya buka folder Controllers kemudian buat file { User.php } fungus file ini yaitu sebagai controllers.

    <img width="693" alt="20" src="https://user-images.githubusercontent.com/62317603/87192859-8de2a780-c321-11ea-8651-0db550cf68f7.PNG">

21. Lalu pindah ke folder Views/templates/content.php . Isi code seperti berikut ini di dalam file content.php.

    <img width="845" alt="21" src="https://user-images.githubusercontent.com/62317603/87192908-b10d5700-c321-11ea-9003-e7dd5860878a.PNG">

22. Kemudian pindah ke file { wrapper.php } , tambahkanlah code seperti berikut ini :

    <img width="817" alt="22" src="https://user-images.githubusercontent.com/62317603/87192971-dc904180-c321-11ea-86f1-83605eb65c7e.PNG">

23. Kembali lagi kedalam folder Controllers/User.php, tambahkanlah code seperti berikut ini :

    <img width="755" alt="23" src="https://user-images.githubusercontent.com/62317603/87193051-0c3f4980-c322-11ea-9e34-1b100aabef25.PNG">

24. Kemudian buka folder Config dan pilih file Router.php. Ubah file pada line ke 19 dan 33 { dari Home menjadi User } disini penggantian Controllers 
    dilakukan karena fungsi tampil sudah dibuat didalam file User.php

    <img width="828" alt="24" src="https://user-images.githubusercontent.com/62317603/87193111-309b2600-c322-11ea-9042-2c55667ec783.PNG">

25. Kemudian buka file header.php, buat link_url untuk menyesuaikan file yang berada di folder lain { = base_url('template') ?> } maksudnya link url 
    buat menyamakan data yang berada di folder template agar sesuai dengan css ataupun js nya.

    <img width="875" alt="25" src="https://user-images.githubusercontent.com/62317603/87193168-5294a880-c322-11ea-81f2-9687a39ac5cb.PNG">

26. Kemudian buka file footer.php, buat link_url untuk menyesuaikan file yang berada di folder lain { = base_url('template') ?> } maksudnya link url 
    buat menyamakan data yang berada di folder template agar sesuai dengan css ataupun js nya.

    <img width="887" alt="26" src="https://user-images.githubusercontent.com/62317603/87193301-9d162500-c322-11ea-937d-60c928af88b9.PNG">

27. Setelah selesai, kita mencoba mengakses localhost:8080 untuk melihat hasil dari codingan login form. Seperti berikut ini tampilannya :

    <img width="762" alt="27" src="https://user-images.githubusercontent.com/62317603/87193464-fa11db00-c322-11ea-9c1c-2fe6ca8f27d8.PNG">

28. Kemudian kita akan membuat menu register, pertama pilih file { auth-register.html } yang berada di folder Public/pages. Kemudian salin seluruh code 
    dan paste ke dalam file { register } dalam folder app/Views

    <img width="896" alt="28" src="https://user-images.githubusercontent.com/62317603/87193544-1f9ee480-c323-11ea-899d-274cfe8bd406.PNG">

29. Setelah data di copy, kita akan menghapus bagian header dan footer. Karena bagian header dan footer tadi sudah dibuat pada file header.php dan 
    footer.php

    <img width="892" alt="29" src="https://user-images.githubusercontent.com/62317603/87194094-570d9100-c323-11ea-8c9f-49a488e0377e.PNG">

30. Buka folder Controllers kemudian tambahkan code berikut pada file User.php. Penambahan method ini berfungsi agar dapat menampilkan menu register.

    <img width="742" alt="30" src="https://user-images.githubusercontent.com/62317603/87194579-86240280-c323-11ea-999e-4a500783c356.PNG">

31. Setelah selesai kita coba mengaksenya dengan localhost/praktikum6/public/user/register .php , nanti akan muncul tampilan seperti berikut ini. Jika 
    tampilannya tidak sesuai bisa diatur sesuai dengan keinginan kita di folder app/config/Views/register.php.

    <img width="835" alt="31" src="https://user-images.githubusercontent.com/62317603/87195171-bd92af00-c323-11ea-9b3e-f1121535c600.PNG">

32. Menambahkan sedikit code pada bagian buat akun agar ketika kita mengklik { Buat Akun } maka akan secara otomatis berpindah ke laman register.

    <img width="635" alt="32" src="https://user-images.githubusercontent.com/62317603/87196057-106c6680-c324-11ea-92c6-39c882e35f16.PNG">

33. Membuat login form terhubung ke database, pertama karena pada template tidak ada { name } pada tombol button, maka kita beri name terlebih dahulu. 
    Untuk code nya cukup { name=”login” } , seperti berikut ini :

    <img width="583" alt="33" src="https://user-images.githubusercontent.com/62317603/87196698-4f022100-c324-11ea-83ea-70cc125413fd.PNG">

34. Setelah itu kita membuat file koneksi terlebih dahulu. Untuk codenya { } , disini perintah mysqli_connect itu menghubung kan ke sql atau database. 
    Kemudian (“localhost”,”root”,””,”prak”) itu maksudnya localhost karena kita berada di dalam folder htdoc xampp, root itu user dari database, yang 
    kosong itu merupakan katasandi database { jika ada diisi, dan jika tidak ada bisa dikosongkan } , dan prak itu adalah nama database yang kita buat 
    tadi. Contohnya kurang lebih seperti berikut ini :

    <img width="777" alt="34" src="https://user-images.githubusercontent.com/62317603/87198252-e0719300-c324-11ea-8005-16b21c9317f6.PNG">

35. Kemudian kita buat button login jika diklik maka akan mengakses koneksi yang telah kita bua tadi. Yaitu dengan code { include"../koneksi.php";} , 
    ../ itu maksudnya letak file koneksi.php berada di luar folder Views. Contohnya seperti berikut ini 

    <img width="296" alt="36" src="https://user-images.githubusercontent.com/62317603/87199279-40683980-c325-11ea-8786-fe148cf6ee63.PNG">

36. Lanjut ke dalam proses pengecekan data yang diinput dengan yang ada didatabase. Codenya {$cek_email = mysqli_query( $conn," Select * FROM user 
    WHERE email ='$email'");} ,pada proses ini terdapat query { select * FROM user Where email =’$email’” } maksudnya query ini mengecek dalam tabel 
    user dimana email yang ada didatabase apakah sama dengan email yang diinputkan pada variabel email.

    <img width="490" alt="37" src="https://user-images.githubusercontent.com/62317603/87199877-9937d200-c325-11ea-8a93-ad57d970966c.PNG">

37. Lalu proses menghitung row, dimana dalam proses ini jika email yang diinput sama dengan yang didatabase akan diberi nilai = 1, jika email yang 
    diinputkan tidak ada maka akan diberi nilai = 0. Codenya { $row = mysqli_num_rows($cek_email);} ,contohnya seperti berikut ini 

    <img width="255" alt="38" src="https://user-images.githubusercontent.com/62317603/87199973-ce442480-c325-11ea-879b-c13d6107c11a.PNG">

38. Kemudian lanjut kedalam proses logika pengecekan data didalam row. Jika data dalam row == 1 atau ditemukan maka akan lanjut ke dalam proses seleksi 
    password, dan jika data dalam row != 1 atau data tidak ditemukan maka akan ada alert/pemberitahuan bahwa email yang diinputkan salah atau tidak 
    terdaftar. Codenya { if ( $row === 1 ) {} else { //alert username salah echo"<script> alert('Email salah atau Email tidak terdaftar')</script>"; }} 
    ,seperti contoh berikut ini :

    <img width="553" alt="39" src="https://user-images.githubusercontent.com/62317603/87200099-106d6600-c326-11ea-9dc8-04756e1a1187.PNG">

39. Kemudian buat code untuk prosedur seleksi password, dengan fungsi { $fetch_password = mysqli_fetch_assoc($cek_email); } ,fungsi fetch ini untuk 
    mengambil password dari database. Untuk contohnya kurang lebih seperti berikut ini :

    <img width="331" alt="40" src="https://user-images.githubusercontent.com/62317603/87200464-ccc72c00-c326-11ea-8f5b-9783e24c8632.PNG">

40. Kemudian lanjut ke perintah untuk mengecek password yang diinput itu sama atau tidak dengan password yang ada didalam database. Dengan code { 
    $cek_password = $fetch_password['password']; } ,seperti contoh berikut ini :

    <img width="307" alt="41" src="https://user-images.githubusercontent.com/62317603/87200541-f7b18000-c326-11ea-93be-cc77ace0e4c8.PNG">

41. Lanjut kelogika pengecekan password yang diinput dengan yang ada didatabase,dengan code { if ( $cek_password <> $password ) {echo" 
    <script>alert('Kata Sandi Salah')</script>";} else {echo"<script>document,location.href='maxim.php'</script>";} }, disini jika $cek_password <> 
    $password maka akan otomatis menampilkan alert/pemberitahuan bahwa Kata Sandi Salah. Sedangakan jika katasandi benar maka akan secara otomatis 
    berpindah ke laman file open.php. Contohnya seperti berikut ini :

    <img width="362" alt="42" src="https://user-images.githubusercontent.com/62317603/87200660-3a735800-c327-11ea-9228-7db77bc44337.PNG">

42. Jika sudah menyelesaikan logika koneksi kedalam database. Sekarang kita lihat dahulu isi dalam tabel user yang ada di database kita. Dengan query { 
    SELECT * FROM 'user'; } ,jika query tersebut dieksekusi maka akan tampil seluruh data yang ada di tabel user. Contohnya seperti berikut ini :
   
    <img width="947" alt="43" src="https://user-images.githubusercontent.com/62317603/87200740-62fb5200-c327-11ea-947a-db3ac4dde734.PNG">

43. Bukalah localhost:8080 Jika kita langsung klik tombol login tanpa mengisi data email dan kata sandi. Maka akan muncul peringatan untuk wajib 
    mengisi email dan kata sandi, seperti contoh berikut ini :

    <img width="398" alt="44" src="https://user-images.githubusercontent.com/62317603/87200847-a48bfd00-c327-11ea-838e-f4fa11f40418.PNG">

44. Sekarang kita mencoba mengisi data dengan kata sandi yang salah. Disini kita menggunakan email = nadellafaktaria@gmail.com dan menggunakan 
    katasandi = 12346. Contohnya seperti berikut ini :
    
    <img width="517" alt="45" src="https://user-images.githubusercontent.com/62317603/87200983-e5841180-c327-11ea-8f3d-a1e094b4b3dc.PNG">

45. Muncul alert yang berisi “localhost:8080 says Kata sandi salah”, seperti contoh berikut ini :

    <img width="957" alt="52" src="https://user-images.githubusercontent.com/62317603/87201039-00568600-c328-11ea-8be0-99543063df65.PNG">

46. Sekarang kita coba untuk login tapi email yang kita inputkan itu tidak terdaftar dalam database. Disini kita menginput email = 
    nadellafaktaria@gmail.co.id dan untuk katasandi = 12345. Disini kita menggunakan katasandi yang benar namun email yang kita inputkan tidak sesuai 
    yang ada didatabase, seperti contoh berikut ini :

    <img width="371" alt="53" src="https://user-images.githubusercontent.com/62317603/87201152-3ac02300-c328-11ea-9585-9b5900f147cb.PNG">

47. Hasilnya akan memunculkan sebuah alert/peringatan bahwa Email salah atau Email tidak terdaftar. Seperti contoh berikut ini :

    <img width="953" alt="54" src="https://user-images.githubusercontent.com/62317603/87201220-5aefe200-c328-11ea-8761-c61389d2fea5.PNG">

48. Membuat data registrasi tersimpan kedalam database. Pertama buka app/Models, kemudian bikin new file dengan nama M_user.php, dan masukkan code 
    seperti berikut ini :

    <img width="622" alt="46" src="https://user-images.githubusercontent.com/62317603/87201347-92f72500-c328-11ea-9ac7-3429bca0952d.PNG">

49. Kemudian tambahkan code { use CodeIgniter\Controller; use App\Models\M_user; } pada file M_user.php.

50. Kemudian buat method regis yang berfungsi untuk menyimpan data inputan kedalam database. Codenya seperti berikut ini :

    <img width="850" alt="47" src="https://user-images.githubusercontent.com/62317603/87201700-51b34500-c329-11ea-91d9-74fd8a1c3a8e.PNG">

51. Kemudian tambahkan code { action="= base_url('User/regis')?>"} ,tujuannya agar method regis di Controllers berfungsi pada menu register.

    <img width="292" alt="48" src="https://user-images.githubusercontent.com/62317603/87201760-6e4f7d00-c329-11ea-94db-615a4f8a5852.PNG">

52. Membuat Flash Data . Pertama buka file User.php difolder app/Controllers. Setelah itu tambahkan code { session()-> 
    setFlashdata('message','Registrasi'); }. Seperti berikut ini : 

    <img width="304" alt="49" src="https://user-images.githubusercontent.com/62317603/87201880-aeaefb00-c329-11ea-8ce3-0ff321fed166.PNG">

53. Kemudian panggil bagian message yang dibuat pada file User.php di file login.php. Code berikut ini akan menampilkan pemberitahuan jika registrasi 
    berhasil. Contoh codenya seperti berikut ini :

    <img width="599" alt="50" src="https://user-images.githubusercontent.com/62317603/87201944-cdad8d00-c329-11ea-8755-755b29fbe434.PNG">

54. Lalu kita buka menu register di localhost/praktikum6/public/user/register.php. Akan muncul tampilan seperti berikut ini, kemudian isi data seperti 
    berikut ini dengan password elieli. Setelah mengisi data tersebut kemudian klik button Daftar.:

    <img width="596" alt="51" src="https://user-images.githubusercontent.com/62317603/87202066-02214900-c32a-11ea-9c2a-12999d103d3d.PNG">

55. Jika berhasil akan muncul Flashdata/pemberitahuan seperti berikut ini :

    <img width="792" alt="56" src="https://user-images.githubusercontent.com/62317603/87202159-2b41d980-c32a-11ea-9976-cc9d22d09696.PNG">

56. Setelah berhasil, buka kembali sqlyog. Kemudian masukkan query “SELECT * FROM 'user'” untuk menampilkan semua data yang ada ditabel user. Seperti 
    dicontoh data Eli Sugigi yang melakukan registrasi sudah tersimpan didalam database kita. Seperti contoh berikut ini :

    <img width="954" alt="57" src="https://user-images.githubusercontent.com/62317603/87202272-69d79400-c32a-11ea-92f9-e5e9ead10c46.PNG">

57. Kemudian kita mencoba login menggunakan akun yang sudah kita registrasi tadi. Kita isi Email = elisugigi@gmail.com dan katasandi = elieli, seperti 
    berikut ini :

    <img width="670" alt="58" src="https://user-images.githubusercontent.com/62317603/87202339-9095ca80-c32a-11ea-9a7d-2799d94c4ad1.PNG">

58. Secara otomatis karena datanya sudah tersimpan kedalam database. Maka akan langsung masuk ke dalam tampilan open.php seperti berikut ini :

    <img width="957" alt="55" src="https://user-images.githubusercontent.com/62317603/87202397-ac996c00-c32a-11ea-8806-be013b4664f7.PNG">