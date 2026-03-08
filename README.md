# Tugas 2 - Implementasi GET Method FastAPI

Repositori ini berisi implementasi RESTful API sederhana menggunakan arsitektur pemisahan file untuk memenuhi Tugas Individu 2 mata kuliah Pemrograman Web Lanjutan.

## Deskripsi
Proyek ini mengimplementasikan operasi CRUD dasar (difokuskan pada metode GET) menggunakan FastAPI dan SQLAlchemy (ORM) dengan database SQLite. Validasi data output ditangani menggunakan Pydantic Schema.

## Struktur Direktori
- `database.py`: Konfigurasi engine database dan session SQLite.
- `models.py`: Definisi struktur tabel fisik di database (SQLAlchemy Model).
- `schemas.py`: Definisi kontrak data API untuk validasi input/output (Pydantic Schema).
- `main.py`: Titik kumpul endpoint API.

## Endpoint API yang Tersedia
- `POST /items/`: Menambahkan data item baru ke dalam database.
- `GET /items/`: Mengambil daftar seluruh item yang ada.
- `GET /items/{item_id}`: Mengambil detail satu item spesifik berdasarkan ID.

## Cara Menjalankan Server Lokal
1. Pastikan Python sudah terinstal, lalu clone repositori ini.
2. Buat dan aktifkan virtual environment (opsional namun disarankan).
3. Instal dependencies dengan perintah:
   ```bash
   pip install fastapi uvicorn sqlalchemy pydantic