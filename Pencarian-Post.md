Modul admin-post memiliki fitur pencarian post yang berbeda dengan module-module admin lainnya, module ini menggunakan term `Query` untuk mencari dan memfilter post.

Pada halaman post index di panel admin terdapat form di kiri atas dengan `placeholder` `Query Posts`. Form ini menerima struktural bahasa yang dikenal oleh system. Struktur umum query pencarian adalah sebagai berikut:

```
$POST_PROPERTY IS ${STRING}
$POST_PROPERTY LIKE ${STRING}
$POST_PROPERTY = ${INTEGER|DATESTRING}
$POST_PROPERTY IN [${STRING}, ${STRING}, $STRING}, ...]
$POST_PROPERTY IN [=${INT}, ${STRING}, =${INT}, ...]
$POST_PROPERTY > ${INTEGER|DATESTRING}
$POST_PROPERTY < ${INTEGER|DATESTRING}
SORT BY $POST_PROPERTY ASC
SORT BY $POST_PROPERTY DESC
```

Penggunaan karakter `=` sebelum nilai akan menganggap nilai adalah integer id object.

## Contoh

Untuk mengambil post dengan property `canal` 'Lifestyle' adalah dengan query:

```
canal IS Lifestyle
```

Lanjutkan dengan memfilter hanya post dengan judul yang memiliki teks `presiden`:

```
canal IS Lifestyle
title LIKE presiden
```

Kemudian, tambahkan lagi filter dari post dengan kategori id 3

```
canal IS Lifestyle
title LIKE presiden
category = 3
```

Lanjut lagi, jika ingin mengambil post hanya yang memiliki tag `Presiden`, `Jokowi`, atau `Jakarta`:

```
canal IS Lifestyle
title LIKE presiden
category = 3
tag IN [Presiden, Jokowi, Jakarta]
```

Tambah lagi filternya dengan mengambil hanya post dengan gallery id 1, 2, 3, atau 4.

```
canal IS Lifestyle
title LIKE presiden
category = 3
tag IN [Presiden, Jokowi, Jakarta]
gallery IN [=1, =2, =3, =4]
```

Kemudian hanya post yang dipublish setelah '2016-06-17':

```
canal IS Lifestyle
title LIKE presiden
category = 3
tag IN [Presiden, Jokowi, Jakarta]
gallery IN [=1, =2, =3, =4]
published > 2016-06-17
```

Jika ingin post yang dipublish di antara 2016-06-17 sampa 2016-06-28:

```
canal IS Lifestyle
title LIKE presiden
category = 3
tag IN [Presiden, Jokowi, Jakarta]
gallery IN [=1, =2, =3, =4]
published > 2016-06-17
published < 2016-06-28
```

Dan akhirnya diurutkan berdasarkan views dari yang paling besar ke paling kecil:

```
canal IS Lifestyle
title LIKE presiden
category = 3
tag IN [Presiden, Jokowi, Jakarta]
gallery IN [=1, =2, =3, =4]
published > 2016-06-17
published < 2016-06-28
SORT BY views DESC
```

Masing-masing keywords harus ditulis dengan UPPERCASE. Penulisan `SORT BY` dan `sort by` dianggap berbeda sehingga mungkin akan menghasilkan *error*.