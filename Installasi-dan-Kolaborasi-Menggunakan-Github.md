Halaman ini ditulis untuk anda yang ingin berkolaborasi dalam project pembuatan aplikasi Ghuroba ini.

Jika anda baru pertama kali, langkah pertama yang harus anda lakukan adalah menginstall **git bash** pada link berikut: [https://git-scm.com/downloads](https://git-scm.com/downloads).
Sebelum memakai git bash, anda terlebih dahulu harus memiliki akun github.
Setelah itu, bukalah program git bash kemudian dan ketik perintah berikut:

`git config --global user.name "username_github_anda"`

`git config --global user.email "email_github_anda"`

Kemudian ikuti langkah-langkah berikut:

1. Buatlah folder baru untuk menyimpan file-file project tersebut. Misalnya di **D:/KajianReactApp**
2. Kemudian masuk ke folder tersebut melalui git bash dengan mengetik perintah cd **D:/KajianReactApp**
3. Ketik perintah-perintah berikut untuk mengunduh file project dari repository github [https://github.com/azhry/kajian-apps.git](https://github.com/azhry/kajian-apps.git):

`git init`

`git remote add origin https://github.com/azhry/kajian-apps.git`

`git pull origin master`

4. Jika ada file yang diubah, untuk _update_ ke repository menggunakan perintah berikut:

`git add .`

`git commit -m "Pesan commit disini"`

`git push origin master`