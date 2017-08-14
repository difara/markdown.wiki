WMSS Indonesian Text Summarizer
====

### Gambaran Umum
Wiki ini diperuntukan kepada user dan/atau peneliti yang akan menggunakan aplikasi WMSS khususnya modul Indonesian Text Summarizer yang saya bangun. Website resmi WMSS dapat anda lihat [disini](http://wmms-project.com/). Aplikasi ini merupakan salah satu modul dari aplikasi besar WMSS (Web Mining Service Solution). Dimana modul ini secara khusus berfungsi untuk melakukan Summarisasi (peringkasan) teks berbahasa Indonesia. Dalam membuat summary tersebut dalam aplikasi ini tidak menggunakan persamaan dan/atau kemiripan secara literal. Namun, untuk mencari kesamaan yang biasanya dilakukan secara literal tersebut dilakukan dengan menghitung perbedaan topik yang memanfaatkan _Latent Dirichlet Alocation_.

### Dependencies
Agar anda dapat menggunakan Aplikasi ini ada beberapa dependencies yang harus anda install terlebih dahulu.
* [Python minimal versi 3.5](https://www.python.org/downloads/)
     
    Namun disarankan untuk menggunakan [Anaconda Python](https://www.continuum.io/downloads) karena telah disediakan secara _native_ beberapa modul _scientiific_ yang diperlukan seperti misalkan numpy.
* [Gensim](https://radimrehurek.com/gensim/) yang digunakan untuk loading model LDA dan perhitungan jarak perbedaannya
* [Sklearn](http://scikit-learn.org/)


### Instruksi Penggunaan
Untuk menggunakan aplikasi ini, anda harus membuat sebuah project baru [django](https://www.djangoproject.com/) atau clone aplikasi core kami yang dapat di download [disini](https://git.stis.ac.id/rahmadyt/WMSS-Core-Berita). Kemudian lakukan langkah-langkah berikut,


* Buat aplikasi django baru dengan menggunkan

```python
django-admin startproject Project_name

```
akan mengenerate sebuah folder dengan nama `Project_name` yang isinya sebagai berikut,

```
 Project_name
 ├───manage.py
 └─── Project_name
        settings.py
        urls.py
        wsgi.py
        __init__.py
```
* Edit file settings.py masukan `Summarizer` kedalam installed_apps yang sudah ada,

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'Summarizer'
]
```
* Edit file urls.py dan masukan line `url(r'^summarizer/', include('summarizer.urls')),` kedalam array urlpatterns

```python
urlpatterns = [
    url(r'^admin/', admin.site.urls),
    url(r'^$', views.homePageView, name='homePageView'),
    url(r'^summarizer/', include('summarizer.urls')),
```
* setelah itu `cd` menggunakan console pada folder root `Project_name` kemudian masukan line berikut

```bash
python manage.py runserver
```

* Akses `localhost:8000/summarizer/summary` untuk membuka tampilan utama seperti berikut,
![index](https://git.stis.ac.id/difara-kent/WMSS-LDASummarizer/uploads/1783851bd1f6a1dd08cae4c60a0ab30a/index.PNG)

* Setelah dimasukan berita dan judul, akan muncul hasil sebagai berikut,
![hasil](https://git.stis.ac.id/difara-kent/WMSS-LDASummarizer/uploads/ebed270291cb2bfeb88a018a95d10336/hasil.PNG)
