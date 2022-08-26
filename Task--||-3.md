# Aplication
Aplication  adalah Application adalah sebuah perangkat lunak komputer yang melakukan fungsi spesifik secara langsung untuk pengguna akhir. Aplikasi dapat berjalan secara mandiri atau secara bersamaan dengan sekelompok program.


***

# Simple aplication menggunakan node.js

1. Pertama-tama kita harus meng-install terlebih engine-nya dahulu. Untuk instalasi kalian bisa menggunakan beberapa perintah dibawah ini.

`curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash`

![Screenshot (107)](https://user-images.githubusercontent.com/111843016/186555539-d93ba41b-ade3-4f1e-bf00-1694de49eb29.png)


2. `node -v` untuk mengecek versi dari node.js

`npm -v`


![Screenshot (108)](https://user-images.githubusercontent.com/111843016/186555541-f2754587-0ff7-4226-85f0-07c4c4567916.png)

3. selanjutnya kita akan menjalankan perintah npm init gunanya untuk mengisiasi project, Hasil dari kalian menjalankan perintah akan membuat file baru dengan nama package.json, package.json ini berisikan isi informasi dari aplikasi yang akan kalian buat.

`npm init -y`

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

( cara penulisan bisa dilihat di gambar )

![Screenshot (110)](https://user-images.githubusercontent.com/111843016/186555545-15d388f0-1c20-44cb-b0f0-5fa16851068f.png)



5. Jika sudah sekarang kita akan coba untuk menjalankan aplikasi sederhana yang sudah kita buat. Untuk menjalankan dapat menggunakan perintah berikut ini.

 `node (nama file).js`

![Screenshot (112)](https://user-images.githubusercontent.com/111843016/186555551-a3dd8064-6d29-49ee-8b90-2472ff629284.png)


6. JSekarang coba akses web browser kalian setelah itu kalian coba akses dengan localhost:3000
![Screenshot (111)](https://user-images.githubusercontent.com/111843016/186555546-252b44cf-cdfe-4405-b698-2c410b17cbe0.png)


***

***

# Simple aplication menggunakan golang

1.Pertama mendownload engine-nya terlebih dahulu

`wget https://golang.org/dl/go1.16.5.linux-amd64.tar.gz && sudo su`

![Screenshot (122)](https://user-images.githubusercontent.com/111843016/186792189-ad2203dc-46ab-477e-a2c0-a16e3086c25d.png)

2. `rm -rf /usr/local/go && tar -C /usr/local -xzf go1.16.5.linux-amd64.tar.gz && exit`

![Screenshot (123)](https://user-images.githubusercontent.com/111843016/186792191-e889a5de-5def-4d70-8fdd-fa755c0035df.png)

3. Untuk mengecek version gunakan

`go version`

![Screenshot (127)](https://user-images.githubusercontent.com/111843016/186792196-73d6926e-c350-462a-be48-b6dc4e0e5d4a.png)

4. Sekarang kita akan membuat aplikasi dengan menggunakan go untuk perintah nya sebagai berikut

`nano index.go`

Setelah itu masukan script

package main

import "fmt"

func main() {
    fmt.Println("Hello World!")
}

lalu tekan ctrl+x lalu tekan y

(untuk cara penulisan bisa di lihat di gambar)
 
![Screenshot (126)](https://user-images.githubusercontent.com/111843016/186792192-ed53cbe7-8e1f-43be-885d-fc3d66224b3e.png)

5. Sekarang jalankan aplikasi go dengan menggunakan perintah berikut.

`go run index.go`

untuk membuild aplikasi bisa dengan

`go build index.go`

lalu untuk menjalankan nya dengan perintah 

`./index`

![Screenshot (129)](https://user-images.githubusercontent.com/111843016/186792201-5ee0fe23-cc8f-44ac-917f-b3e64cd9515e.png)


***

# Simple aplikasi dengan python

1. install package manager dari python3 terlebih dahulu, menggunakan perintah berikut ini. 

`sudo apt install python3-pip`

![Screenshot (130)](https://user-images.githubusercontent.com/111843016/186794175-6c626115-01cd-4bb5-87f7-b1109c5ba3b4.png)

2. `pip install flask`

PIP adalah sebuah package management system yang biasa digunakan untuk mengatur dan menginstall package yang berisi modul-modul Python. PIP digunakan untuk menginstall Flask karena Flask ditulis dan dikembangkan dengan bahasa dan modul-modul pemrograman Python. Dengan menggunakan PIP, semua hal yang dibutuhkan untuk instalasi Flask akan diunduh dan dipasang dalam satu perintah.

![Screenshot (132)](https://user-images.githubusercontent.com/111843016/186794179-58b3f48f-6ddb-4e91-a4f0-ae271f6717f8.png)

3. Sekarang kita mencoba untuk membuat aplikasi sederhana menggunakan Python3.

Pertama buat file terlebih dahulu dengan nama index.py lalu masukan contoh script di bawah ini

`nano index.py`

from flask import Flask

app = Flask(__name__)

@app.route("/")

def helloworld():
    
    return "Hello World"

if __name__ == "__main__":
    app.run(0.0.0.0)

(untuk penulisan mohon di perhatikan seperti gambar di bawah)

![Screenshot (133)](https://user-images.githubusercontent.com/111843016/186794180-7a1d6493-1301-4df5-b6b0-9fe4f5383434.png)

4. jika sudah kita bisa menjalankan nya dengan perintah

`python3 index.py` 

![Screenshot (134)](https://user-images.githubusercontent.com/111843016/186794181-d15ca0eb-a7be-4f69-8ece-8b4a9e5c7a7a.png)

5. Sekarang kita coba akses web browser dengan localhost:5000

![Screenshot (135)](https://user-images.githubusercontent.com/111843016/186794186-c2380bbc-46ff-4cb3-8a8d-024b7e483c30.png)
