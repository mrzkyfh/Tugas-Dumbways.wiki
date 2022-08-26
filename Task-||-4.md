# GIT

Git adalah salah satu version control system yang diciptakan oleh Linus Torvalds, dengan fitur unggulannya yaitu distributed revision control yang artinya penyimpanan git tidak hanya berada dalam satu tempat saja. Tetapi semua orang yang terlibat dalam pengkodean proyek akan menyimpan database git, sehingga akan memudahkan dalam mengelola proyek baik offline maupun online.


***

# git config

`git config --global user.name "your.github-user.name"`

`git config --global user.email "your.github-user.email"`

Jika kalian sudah menjalankan perintah di atas, kalian bisa cek user.name dan user.email kalian sudah tepat atau belum dengan menggunakan perintah dibawah ini.

`git config --list`

![Screenshot (136)](https://user-images.githubusercontent.com/111843016/186805051-42a0bfe6-7a2b-4587-9f5f-2f8341fe82e1.png)

# SSH key untuk Github
SSH key berguna untuk mengintegrasikan antara repository local anda dengan platform github. Lalu mungkin kalian bertanya bagaimana cara untuk mendapatkan SSH key, serta bagaimana cara untuk mengintegrasikan nya.

## 1 Generate SSH key
Untuk mendapatkan SSH key kalian dapat menggunakan perintah dibawah ini.

`ssh-keygen`

![Screenshot (137)](https://user-images.githubusercontent.com/111843016/186805495-127b21af-70e5-4a69-96fa-d481b800e45d.png)

## 2. SSH key Location

Jika kalian sudah menjalankan perintah sebelumnya maka kalian sudah berhasil untuk men-generate SSH key yang akan kalian gunakannya. Untuk lokasi SSH key yang sudah kalian generate tadi berada di .ssh/id_rsa.pub. Jika sudah lakukan copy pada SSH-key tersebut.

`cat .ssh/id_rsa.pub`

![Screenshot (139)](https://user-images.githubusercontent.com/111843016/186806329-22b19bd0-5672-45c5-8aa0-95b9526c3da2.png)


## 3. Menambahkan ssh kedalam github setting

copy SSH-key masukkann kedalam config github

Jika sudah langsung tekan saja di bagian New SSH key.
 
![Screenshot (143)_LI](https://user-images.githubusercontent.com/111843016/186805927-cab07942-5c17-439b-a58b-cc4d82ee3626.jpg)

Setelah itu masukkan saja SSH key yang sudah kalian copy tadi kebagian key. Jika sudah Langsung saja save dengan menge-klik bagian Add SSH key.

![Screenshot (141)](https://user-images.githubusercontent.com/111843016/186806546-595a6b9f-d8a1-46f0-b16b-79a1aefcbd66.png)

![Screenshot (145)](https://user-images.githubusercontent.com/111843016/186807258-caaf1935-e78e-48f5-8334-41234539fb2e.png)

## 4. 4 Check Connection

Jika kalian sudah melakukan semua step di atas maka kalian sudah berhasil meng-koneksikan local kalian dengan Github.

Untuk make sure apakah sudah terkoneksi kita bisa menggunakan perintah di bawah ini.

![Screenshot (146)](https://user-images.githubusercontent.com/111843016/186807714-bc8adcac-71be-4028-b908-f6d6a793dbe9.png)


***

# Repository
Reporsitory adalah tempat untuk menampung setiap perubahan pada git. Misalkan kita memiliki sebuah directory yang menggunakan git artinya directory tersebut adalah sebuah repository

Untuk cara pertama membuat repository sendiri kita bisa menggunakan perintah berikut :
git init (nama-repository-yang-kalian-inginkan)

`git init testing`

![Screenshot (156)](https://user-images.githubusercontent.com/111843016/186808396-e2126b6f-6841-4bca-a935-e6fbb98d26d1.png)


***

# Git ignore
.gitignore adalah sebuah file yang berisi daftar nama-nama file dan direktori yang akan diabaikan/diasingkan oleh git. Perubahan apapun yang kita lakukan terhadap file dan direktori yang sudah masuk ke dalam daftar .gitignore tidak akan dicatat oleh git.

Berikut cara pembuatan gitignore:

* Buat beberapa file terlebih dahulu

`touch file1 file2 file3`

jangan lupa buat file .gitignore

* Setelah itu kita coba cek menggunakan perintah git status

`git status`
 
![Screenshot (147)](https://user-images.githubusercontent.com/111843016/186808853-7f5c1cdf-2e7f-4fcc-bb3b-c189b67645bf.png)

* lalu `sudo nano .gitignore` tulis file yang ingin di asingkan 

![Screenshot (148)](https://user-images.githubusercontent.com/111843016/186809177-77d86be9-c504-4f63-bbf1-ad295a595274.png)

* ika sudah sekarang kita cek lagi apakah file3 masih terbaca atau tidak dengan menggunakan perintah `git status`

![Screenshot (149)](https://user-images.githubusercontent.com/111843016/186809683-e07ed315-3136-4bea-ae25-35504c50180f.png)


***
# Git add dan Commit
## Git Condition 
Berikut adalah beberapa tahapan di git:

## 1. Modified
Modified adalah tahapan dimana revisi atau perubahan sudah dilakukan, tetapi belum ditandai dan belum disimpan ke dalam database git.

## 2. Staged
Staged adalah kondisi dimana revisi sudah di tandai, tetapi belum disimpan di database git. Untuk mengubah kondisi dari modified ke staged gunakan perintah git add

## 3. Commited
Commited adalah kondisi dimana revisi sudah disimpan dalam database git. Untuk mengubah kondisi dari staged ke commited gunakan perintah git commit

# Git add

ini kita sudah melakukan kondisi pertama yaitu modified, dengan membuat beberapa file yaitu file1, file2, dan file3. Sekarang kita akan menggunakan perintah git add.

### git add file3
`git add file3`

`git add .` (untuk add semua file)

keterangan : akan melakukan stage pada file3

![Screenshot (150)_LI](https://user-images.githubusercontent.com/111843016/186810438-9789db83-8a5f-41c4-9bff-fb4dad4337e3.jpg)

## Git commit
Sekarang kita berada pada tahap staged, yang terakhir adalah commit.

### 1. git commit
Untuk membuat commit kalian harus menjalankan perintah git commit

`git commit -m "pesan apa aja terserah`

![Screenshot (151)](https://user-images.githubusercontent.com/111843016/186810752-f285c2a1-07a2-47f1-9c90-071d94afeeff.png)
"

# Git push
Git push merupakan proses upload data yang ada di database git local ke database git di server. Untuk melakukan hal tersebut kita harus melakukan perintah di bawah ini.

`git push origin master`

![Screenshot (152)](https://user-images.githubusercontent.com/111843016/186811182-c5ed3783-4129-4d54-8fac-13488d67bc00.png)

Keterangan

origin adalah nama remote yang sudah kalian tambahkan tadi.

master adalah branch default yang ada di local kita.

Jika kalian sudah melakukan perintah di atas, sekarang buka github kalian lalu lakukan refresh pada web browser kalian. Maka file-file yang berada di local kalian sebelumnya sudah ter-upload ke dalam Github.

![Screenshot (154)](https://user-images.githubusercontent.com/111843016/186811272-ffcb5ded-cfe2-4edc-843b-b1c2631dbcb4.png)

# Git branch

Git branch merupakan perintah yang dibuat untuk membuat versi dari sebuah repository. Seperti kita melakukan clone terhadap sebuah folder dimana folder lainnya dapat diubah atau dihapus lebih leluasa.

Penggunaan di lapangan, git branch digunakan untuk membuat versi :

* Development
* Staging
* Production

`git branch (name branch)`

keterangan : membuat branch dengan nama development

`git checkout (name branch)`

keterangan : untuk berpindah branch

`git branch -m (name branch)`

keterangan : untuk membuat branch baru serta pindah kedalam branch tersebut

`git branch -a`

keterangan : untuk melihat list branch yang dimiliki.

# Git pull
Git pull merupakan perintah yang dilakukan untuk menyamakan perubahan yang terjadi pada server git, karena git digunakan untuk kolaborasi pasti akan ada perubahan dari user lain baik itu mengupdate kode ataupun menghapus file. Maka dari itu untuk menyamakan setiap perubahan yang telah dilakukan dapat menggunakan git pull

`git pull origin (branch you want to pull)`

![Screenshot (157)](https://user-images.githubusercontent.com/111843016/186812461-e02ea5a6-ea36-4daf-ae97-d61f60c4fbca.png)
