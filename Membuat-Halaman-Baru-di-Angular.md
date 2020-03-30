1. Sebelum membuat halaman baru di angular kita harus masuk ke project yang sudah di buat sebelumnya dengan perintah cd namaproject kemuadian ng serve.
![1](https://user-images.githubusercontent.com/62323154/77916771-d078fa80-72c3-11ea-8354-fd5b0f1c2e69.PNG)

2. kemudian ketikan perintah  ng generate component home.(misalnya disini saya membuat halaman home)
![2](https://user-images.githubusercontent.com/62323154/77917086-47ae8e80-72c4-11ea-996c-38708ebebba6.PNG)

3. import di app-router.module.ts dengan menggunakan import { HomeComponent } from './home/home.component';
![3](https://user-images.githubusercontent.com/62323154/77917418-c1467c80-72c4-11ea-946b-26458f46e5f3.PNG)


4. kemudian Buat object baru
![4](https://user-images.githubusercontent.com/62323154/77917843-3e71f180-72c5-11ea-9830-101000ece52e.PNG)

5. Kemudian buat router untuk mengarahkan halaman home ke halamanya sendiri.
![5](https://user-images.githubusercontent.com/62323154/77918678-6b72d400-72c6-11ea-8137-5f1843a4e859.PNG)

 