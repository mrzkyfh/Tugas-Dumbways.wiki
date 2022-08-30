# CI/CD
## 1.1 Apa itu CI/CD?

CI/CD atau Continuous Integration dan Continuous Deployment merupakan metode untuk mengirimkan perubahan code secara terus menerus hingga aplikasi dapat release ke publik dengan otomatis.

Continuous integration merupakan proses otomatis untuk memastikan semua code sudah berjalan dengan baik, jika terjadi error maka proses tersebut akan diulangi dari awal hingga code tersebut sudah tidak ada error.

Continuous deployment merupakan proses otomatis agar aplikasi yang telah siap di kirim ke server hingga aplikasi dapat diakses secara public.
1.2 Kenapa menggunakan CI/CD
1. Tanpa menggunakan CI/CD
Proses penyebaran aplikasi dilakukan secara manual
Risiko aplikasi tidak berfungsi ketika production lebih besar
Rollback ke versi sebelumnya akan lebih sulit jika dilakukan manual
2. Jika menggunakan
Dapat menyebarkan aplikasi sesuai dengan permintaan
Dapat mengurangi risiko aplikasi tidak berfungsi ketika production
Dapat dengan mudah di rollback ke versi sebelumnya jika terjadi error


***

1. Git clone `Git clone ......`

Git clone merupakan sebuah perintah yang digunakan untuk membuat salinan repository lokal.

![Screenshot (158)](https://user-images.githubusercontent.com/111843016/187410140-2355d2ab-c4a9-4635-b7da-0a80d4a6410d.png)

2. Jadikan repository dengan masuk ke dalam directory lalu jalankan perintah `git init`

![Screenshot (159)](https://user-images.githubusercontent.com/111843016/187410150-93c21751-f320-4040-b017-b89d96c956de.png)

3. Lalu masuk ke public cari file index.html dan ubah title nya lalu pencet ctrl + x untuk keluar

![Screenshot (160)](https://user-images.githubusercontent.com/111843016/187410151-30b9bce9-318e-4730-9ac9-c9dc6fe6453f.png)

4. Setelah itu kita staged untuk menandai dengan perintah `git add .` 
   coba cek menggunakan perintah `git status`

![Screenshot (161)](https://user-images.githubusercontent.com/111843016/187410153-fc4db331-9942-45c1-ac76-a0d8c4062b87.png)

5. lalu kita lakukan commit dengan perintah `git commit -m "isi bebas"`

![Screenshot (162)](https://user-images.githubusercontent.com/111843016/187410155-6c44211c-1e5a-4e35-aec0-f2ab854bba58.png)

6. kita cek apakah sudah di remote jika belum maka kita harus me remote agar bisa lanjut ke push dengan perintah `git remote add ... (nama branch)`

Setelah itu kita lakukan push dengan peritah `git push github main`

![Screenshot (163)](https://user-images.githubusercontent.com/111843016/187410157-fe2e8947-55f7-4817-91a2-33be28c43fe1.png)

7. lalu kita refresh github untuk melihat apakah kita sudah berhasil melakukan push

![Screenshot (164)](https://user-images.githubusercontent.com/111843016/187410163-63638ac2-7257-4251-917e-4990e4de7fb1.png)

8. Jika sudah kita akan menjalankan aplikasi di Cloudflare untuk mengecek apakah aplikasi tidak ada error

klik create new project  

![Screenshot (165)](https://user-images.githubusercontent.com/111843016/187410165-14b52e7e-7265-433d-bd65-93e7e0f030c3.png)

9. connect to git 

![Screenshot (166)](https://user-images.githubusercontent.com/111843016/187410168-3a9d5c23-22e9-493b-9bfe-751a54cae303.png)

10. pilih repository yang berisi branch dan file yang akan di test 

![Screenshot (167)](https://user-images.githubusercontent.com/111843016/187410171-3a933922-65f2-45a7-9ee7-99c06c7f34d7.png)

11. lalu pilih branch yang berisi file tersebut 

![Screenshot (168)](https://user-images.githubusercontent.com/111843016/187410177-0dfeea83-abaf-46a5-a5c0-a95db281b0e6.png)

12. tunggu sampai deployment selesai

![Screenshot (169)](https://user-images.githubusercontent.com/111843016/187410179-d8cc788a-e4f5-46c2-a18d-af6e89469374.png)

13. jika sudah selesai akan ada link untuk melihat aplikasi kita coba klik untuk melihat 

![Screenshot (170)](https://user-images.githubusercontent.com/111843016/187410183-366b8fe4-be93-4391-b512-c4386745af42.png)

14. dan selesai 

![Screenshot (171)](https://user-images.githubusercontent.com/111843016/187410188-dc0adcf3-f09a-492e-b5f5-efa805149b02.png)
