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
18.