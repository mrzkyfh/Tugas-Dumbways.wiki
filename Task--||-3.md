# Aplication
Aplication  adalah Application adalah sebuah perangkat lunak komputer yang melakukan fungsi spesifik secara langsung untuk pengguna akhir. Aplikasi dapat berjalan secara mandiri atau secara bersamaan dengan sekelompok program.


***

# Cara install dan menjalankan node.js 

1. Pertama-tama kita harus meng-install terlebih engine-nya dahulu. Untuk instalasi kalian bisa menggunakan beberapa perintah dibawah ini.

curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash

![Screenshot (107)](https://user-images.githubusercontent.com/111843016/186555539-d93ba41b-ade3-4f1e-bf00-1694de49eb29.png)


2. node -v untuk mengecek versi dari node.js

npm -v 


![Screenshot (108)](https://user-images.githubusercontent.com/111843016/186555541-f2754587-0ff7-4226-85f0-07c4c4567916.png)

3. selanjutnya kita akan menjalankan perintah npm init gunanya untuk mengisiasi project, Hasil dari kalian menjalankan perintah akan membuat file baru dengan nama package.json, package.json ini berisikan isi informasi dari aplikasi yang akan kalian buat.

**npm init -y**

![Screenshot (109)](https://user-images.githubusercontent.com/111843016/186555543-d9ca1485-e02c-4748-94c4-eee2d340c849.png)

4. Selanjutnya Jika sudah buat file dengan nama index.js, lalu masukan script dibawah ini
nano index.js
index.js
const express = require("express");
const app = express();
const port = 3000;

app.get("/", (req, res) => {
  res.send("Hello World!");
});

app.listen(port, () => {
  console.log(`Example app listening on port ${port}`);
});


![Screenshot (110)](https://user-images.githubusercontent.com/111843016/186555545-15d388f0-1c20-44cb-b0f0-5fa16851068f.png)



5. Jika sudah sekarang kita akan coba untuk menjalankan aplikasi sederhana yang sudah kita buat. Untuk menjalankan dapat menggunakan perintah berikut ini.

 node (nama file).js

![Screenshot (112)](https://user-images.githubusercontent.com/111843016/186555551-a3dd8064-6d29-49ee-8b90-2472ff629284.png)


6. JSekarang coba akses web browser kalian setelah itu kalian coba akses dengan localhost:3000
![Screenshot (111)](https://user-images.githubusercontent.com/111843016/186555546-252b44cf-cdfe-4405-b698-2c410b17cbe0.png)

