# TUGAS 3

## 1. Kepentingan _data-delivery_ dalam implementasi sebuah platform.
Data-delivery merupakan **penyajian atau penerimaan data** oleh user. Suatu platform sangat mungkin memerlukan data-delivery. Jika dalam suatu platform membutuhkan fitur seperti penyampaian informasi, konten video atau mungkin berita, maka platform tersebut akan memerlukan proses konfigurasi, pengiriman, dan penerimaan data. Ambillah contoh yang sering kita pakai seperti ojek online dan online food. Pemesanan makanan online mengimplementasikan data-delivery seperti saat kita memesan, saat pengantar sudah jalan, dan saat makanan sudah sampai. Segala perubahan data tersebut ditampilkan sehingga segala pengguna dalam transaksi tersebut dapat **memastikan kondisinya masing-masing**. Data delivery merupakan proses krusial yang dibutuhkan dalam penyajian data di dalam suatu platform.

## 2. JSON vs XML
JSON dan XML merupakan dua representasi data yang kerap dipakai dalam web service. Secara sejarah, XML ditemukan lebih dahulu pada tahun 1998 dan disusul dengan JSON pada tahun 2001. Sekarang JSON lebih terkenal dipakai untuk web service API dikarenakan beberapa keunggulannya dibanding XML; json menggunakan objek dictionary dan list yang mudah di-recognize oleh beberapa bahasa pemrograman, objek json sangat mudah untuk di-retrieve dengan contoh _data.name_, json menggunakan struktur key value yang mudah untuk diliat. Dengan beberapa alasan tersebut, hampir komunitas pengembang software setuju bahwa JSON merupakan representasi data yang lebih efektif digunakan dibanding XML. Meskipun begitu, karena XML memang keluaran yang lebih awal, terdapat beberapa sistem lama (legacy system) yang masih menerapkan pemakaian XML, sistem ini sayangnya susah dirancang untuk pemindahan pada JSON, maka segala developer yang mengurus harus tetap memahami cara XML bekerja.

## 3. Fungsi method is_valid()
Method is_valid() dalam project dipanggil setelah pembuatan objek ProductForm guna menvalidasi objek yang dibuat. Tanpa method is_valid(), maka form yang dibuat akan memiliki kemungkinan hasil yang tidak diinginkan.
Hal-hal yang divalidasi seperti memastikan semua fields terisi (bagi yang wajib diisi), memastikan tipe data yang dimasukkan sesuai, memberi validator pada field yang membutuhkan format sesuai (url, EmailField dll). 

## 4. csrf_token
Jika diliat pada file create_product.html, kita dapat melihat adanya {% csrf_token %} di dalam form element. CSRF merupakan singkatan dari _Cross-Site Request Forgery_, yang merupakan penyerangan cyber seorang exploiter. CSRF bekerja dengan cara orang yang tidak bertanggung jawab akan membuat website dengan tampilan normal. Di dalam website tersebut suatu button atau element interaksi lain dari web akan menimbulkan suatu request (biasanya POST) ke domain lain untuk mereka melakukan eksploitasi jahat seperti penghapusan akun, atau mungkin melakukan pengiriman data kredensial kepada penyerang tersebut. Dari situlah datang csrf_token sebagai layer of defense untuk melawan serangan CSRF. Di belakang form yang telah dibuat, dibuatlah suatu token validasi panjang yang dicocokkan setiap adanya POST request yang datang. Pada user yang memang datang dari domain yang sama, mereka akan secara otomatis menyimpan csrf_token tersebut dalam cookies, data tersebut yang nantinya akan memastikan bahwa user melakukan POST request dalam domain yang sama, dan bukan dari domain lain atau cross-site.

## 5. Implementasi CheckList
### Persiapan Forms Product
Kita siapkan project kita dengan membuat form yang nantinya digunakan untuk membuat suatu product baru. Buatlah forms.py di dalam main App.
```python
from django.forms import ModelForm
from main.models import Product

class ProductForm(ModelForm):
    class Meta:
        model = Product
        fields = ["name", "description", "category", "price", "thumbnail", "is_featured"]

test


### Konfigurasi Main Page
### Template-template HTML untuk Product
### Konfigurasi URL
### Pembuatan Fungsi Render Products
### View XML dan JSON


## 6. Feedback untuk Asisten Dosen Tutorial 2
Tidak ada, terimakasih Kak.
