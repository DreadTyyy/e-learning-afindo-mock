# Dokumentasi Data Kursus | Studi Kasus Afindo

## Struktur Database
Detail mengenai struktur database dapat dilihat melalui [DB_STRUCTURE.md](DB_STRUCTURE.md)

## Reponse API
Menampilkan contoh detail respon JSON pengambilan data dari repository ini.

### GET courses [`/courses`]
Mengambil semua list data kursus yang ada

```json
    {
        "data": [
            {
                "id": "c1",
                "title": "Dasar Pemrograman Dart",
                "description": "Mempelajari sintaks dasar Dart sebagai bekal membangun aplikasi Flutter.",
                "instructor": "Rina Wijaya",
                "thumbnailUrl": "https://google.com",
                "total_lessons": 8
            }, ...
        ]
    }
```

### GET lessons course [`/courses/${id}`]
Mengambil list kelas sesuai dengan kursus yang dipilih

```json
    {
        "data": [
                {
                    "id": "c1-l1",
                    "title": "Variabel dan Tipe Data",
                    "videoUrl": "https://flutter.github.io/assets-for-api-docs/assets/videos/butterfly.mp4",
                    "duration": 3600
                },
                {
                    "id": "c1-l2",
                    "title": "Percabangan dan Perulangan",
                    "videoUrl": "https://flutter.github.io/assets-for-api-docs/assets/videos/bee.mp4",
                    "duration": 3600
                }
            ]
    }
```

## Notes
- Endpoint disesuaikan dengan efisiensi dan kebutuhan yang diperlukan oleh FrontEnd. Data list kursus dan detail kursus sekarang dijadikan satu melalui endpoint `/courses`. Jika pada detail kursus memerlukan tambahan data lain, maka dapat dibuat endpoint baru untuk mendapatkan data detail kursus.