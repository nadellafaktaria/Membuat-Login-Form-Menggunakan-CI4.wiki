**Langkah-langkah **

1.  Sebelumnya kemarin kita sudah install CI untuk membubat Form Login, selanjutnya kita menggunakan folder project kemarin, baik databasenya juga, hanya 
    saja sekarang kita hanya perlu menambahkan file "User_login, User_model, & User_View" seperti berikut :
    
    ![1](https://user-images.githubusercontent.com/62317603/87875597-92cbe900-c9fc-11ea-8a01-871bfe2ff466.PNG)

2.  Berikutnya kita isi file User_model.php yang telah dibuat dengan sebagai berikut :
    untuk menampilkan fungsi "getUser, saveUser, updateUser, deleteUser" disini "user" merupakan nama table yang ada pada database.
    
    ![2](https://user-images.githubusercontent.com/62317603/87875648-f2c28f80-c9fc-11ea-80ed-36e755dc70d7.PNG)

3.  Kemudian kita isi file User_login.php yang telah dibuat kemudian ketikan kode berikut: pada public function index terdapat /user_view itu merupakan 
    file view yang akan di tampilkan sebagai berikut ;

    ![3](https://user-images.githubusercontent.com/62317603/87875807-1803cd80-c9fe-11ea-8af4-fdcfa46f6250.PNG)
    ![4](https://user-images.githubusercontent.com/62317603/87876012-3ddda200-c9ff-11ea-9370-faa6e3e95645.PNG)

4.  Lalu isikan file view bernama User_view.php dengan mengetikan kode sebagai berikut ;

    ![5](https://user-images.githubusercontent.com/62317603/87876481-8ea2ca00-ca02-11ea-94be-b15610006459.PNG)
    ![6](https://user-images.githubusercontent.com/62317603/87876553-053fc780-ca03-11ea-9e93-ee731c81bcfe.PNG)
    ![7](https://user-images.githubusercontent.com/62317603/87876610-64054100-ca03-11ea-85bc-2cd6f6cb7bb7.PNG)
    ![8](https://user-images.githubusercontent.com/62317603/87876637-b3e40800-ca03-11ea-8b03-c20bc5b77bf8.PNG)
    ![9](https://user-images.githubusercontent.com/62317603/87876644-c78f6e80-ca03-11ea-8542-3d428cbebb83.PNG)
    ![10](https://user-images.githubusercontent.com/62317603/87876650-d0804000-ca03-11ea-9246-5690e0198a3b.PNG)
    ![11](https://user-images.githubusercontent.com/62317603/87876706-366cc780-ca04-11ea-94aa-7c3b1532684c.PNG)
     
    
5.  Selanjutnya kita liat tampilan hasilnya dengan mengetikkan _http://localhost/sistem-login/public/user_login/index_ pada 
    browser sebagai berikut ;
   
   ![12](https://user-images.githubusercontent.com/62317603/87876738-62884880-ca04-11ea-8526-18f99bde458d.PNG)

6.  Jika ingin menambahkan user baru tampilannya sebagai berikut ;

    ![13](https://user-images.githubusercontent.com/62317603/87876743-687e2980-ca04-11ea-8618-826883aacd02.PNG)    

7.  Edit User tampilannya sebagai berikut ;

    ![14](https://user-images.githubusercontent.com/62317603/87876747-6e740a80-ca04-11ea-8200-4d44359bb03b.PNG)

8.  Jika ingin menghapus data user tampilannya sebagai berikut ;

   ![15](https://user-images.githubusercontent.com/62317603/87876962-a4fe5500-ca05-11ea-82a4-569a24f62c7e.PNG)


9.  Agar saat kita klik login lalu bisa masuk ke dalam tampilan CRUD maka caranya Buka bagian view login.php lalu ketikkan 
    _  Echo”<script>document,location.href=’user_login/index’</script>”;_ .Di bagian user_login/index user_login merupakan nama 
    controller, sedangkan index merupakan nama functionnya. jadi jika kita login dengang email dan password yang sudah terdaftar 
    maka akan otomatis menuju ke halaman CRUD. contoh seperti pada gambar dibawah ini ;

    ![16](https://user-images.githubusercontent.com/62317603/87876884-29040d00-ca05-11ea-988c-6efc0737c5d3.PNG)

10. Sedangkan saat kita klik tombol log out agar menuju ke halaman login adalah dengan mengetikkan kode sebagai berikut ;
  
    ![17](https://user-images.githubusercontent.com/62317603/87876891-315c4800-ca05-11ea-9e8e-847520a3eb72.PNG)
    
