#Laporan Praktikum
[230104040207_LIRA_ANGGRAINI_P6.pdf](https://github.com/user-attachments/files/24231909/230104040207_LIRA_ANGGRAINI_P6.pdf)

# RESTful API Best Practices - Products API

## Deskripsi Project
Project ini merupakan implementasi RESTful API menggunakan Express.js yang menerapkan 7 prinsip RESTful dalam pengelolaan data produk. API ini menyediakan operasi CRUD lengkap dengan validasi input dan penanganan error yang terstandar.

## Teknologi yang Digunakan
- **Node.js** v18+
- **Express.js** - Web framework
- **Morgan** - HTTP request logger
- **Nodemon** - Development tool untuk auto-restart server

## Fitur Utama
- ✅ CRUD Operations lengkap (Create, Read, Update, Delete)
- ✅ Partial Update dengan PATCH
- ✅ Validasi input untuk field wajib
- ✅ Error handling terpusat
- ✅ Response JSON yang konsisten
- ✅ HTTP Status Code sesuai standar
- ✅ Request logging
- ✅ Health check endpoint

## Struktur Project
```
P6-RESTful-BestPractice/
├── src/
│   ├── data/
│   │   └── products.data.js          # Data produk (in-memory)
│   ├── middlewares/
│   │   ├── validateProduct.js        # Middleware validasi input
│   │   └── errorHandler.js           # Middleware error handling global
│   ├── routes/
│   │   └── products.routes.js        # Endpoint routing produk
│   └── utils/
│       └── apiResponse.js            # Helper untuk format response
├── evidence/                          # Screenshot hasil testing
├── app.js                            # Entry point aplikasi
├── package.json
└── README.md
```

## Instalasi dan Menjalankan Project

### 1. Install Dependencies
```bash
npm install
```

### 2. Jalankan Development Server
```bash
npm run dev
```

Server akan berjalan di `http://localhost:3000`

### 3. Jalankan Production Server
```bash
npm start
```

## API Endpoints

### Base URL
```
http://localhost:3000/api
```

### Daftar Endpoint

| Method | Endpoint | Deskripsi | Status Code |
|--------|----------|-----------|-------------|
| GET | `/api/health` | Health check API | 200 OK |
| GET | `/api/products` | Mendapatkan semua produk | 200 OK |
| GET | `/api/products/:id` | Mendapatkan produk berdasarkan ID | 200 OK, 404 Not Found |
| POST | `/api/products` | Menambah produk baru | 201 Created, 400 Bad Request |
| PUT | `/api/products/:id` | Update produk lengkap | 200 OK, 400 Bad Request, 404 Not Found |
| PATCH | `/api/products/:id` | Update sebagian data produk | 200 OK, 404 Not Found |
| DELETE | `/api/products/:id` | Menghapus produk | 200 OK, 404 Not Found |

### Detail Endpoint

#### 1. Health Check
**GET** `/api/health`

Response:
```json
{
  "status": "ok"
}
```

#### 2. Get All Products
**GET** `/api/products`

Response Success (200):
```json
{
  "success": true,
  "message": "Data produk berhasil diambil",
  "data": [
    {
      "id": 1,
      "name": "Laptop",
      "price": 15000000,
      "stock": 10
    }
  ]
}
```

#### 3. Get Product by ID
**GET** `/api/products/:id`

Response Success (200):
```json
{
  "success": true,
  "message": "Produk ditemukan",
  "data": {
    "id": 1,
    "name": "Laptop",
    "price": 15000000,
    "stock": 10
  }
}
```

Response Not Found (404):
```json
{
  "success": false,
  "message": "Produk dengan ID 999 tidak ditemukan"
}
```

#### 4. Create Product
**POST** `/api/products`

Request Header:
```
Content-Type: application/json
```

Request Body:
```json
{
  "name": "Smartphone",
  "price": 5000000,
  "stock": 20
}
```

Response Success (201):
```json
{
  "success": true,
  "message": "Produk berhasil ditambahkan",
  "data": {
    "id": 4,
    "name": "Smartphone",
    "price": 5000000,
    "stock": 20
  }
}
```

Response Validation Error (400):
```json
{
  "success": false,
  "message": "Field 'name' wajib diisi"
}
```

#### 5. Update Product (Full)
**PUT** `/api/products/:id`

Request Header:
```
Content-Type: application/json
```

Request Body:
```json
{
  "name": "Laptop Gaming Updated",
  "price": 20000000,
  "stock": 5
}
```

Response Success (200):
```json
{
  "success": true,
  "message": "Produk berhasil diupdate",
  "data": {
    "id": 1,
    "name": "Laptop Gaming Updated",
    "price": 20000000,
    "stock": 5
  }
}
```

#### 6. Update Product (Partial)
**PATCH** `/api/products/:id`

Request Header:
```
Content-Type: application/json
```

Request Body (contoh update price saja):
```json
{
  "price": 18000000
}
```

Response Success (200):
```json
{
  "success": true,
  "message": "Produk berhasil diupdate sebagian",
  "data": {
    "id": 1,
    "name": "Laptop Gaming",
    "price": 18000000,
    "stock": 10
  }
}
```

#### 7. Delete Product
**DELETE** `/api/products/:id`

Response Success (200):
```json
{
  "success": true,
  "message": "Produk dengan ID 1 berhasil dihapus"
}
```

Response Not Found (404):
```json
{
  "success": false,
  "message": "Produk dengan ID 999 tidak ditemukan"
}
```

## Penerapan 7 RESTful Principles

### 1. Resource-Oriented URI ✅
- Menggunakan kata benda jamak: `/products`
- Tidak menggunakan verb dalam URL seperti `/getAllProducts` atau `/createProduct`
- URI yang jelas dan mudah dipahami

### 2. Proper HTTP Methods ✅
- **GET** - Mengambil data (read)
- **POST** - Membuat data baru (create)
- **PUT** - Update data lengkap (full update)
- **PATCH** - Update data sebagian (partial update)
- **DELETE** - Menghapus data

### 3. Stateless Communication ✅
- Server tidak menyimpan session state
- Setiap request bersifat independen dan membawa semua informasi yang dibutuhkan
- Tidak ada dependency antar request

### 4. Consistent HTTP Status Codes ✅
- **200 OK** - Request berhasil (GET, PUT, PATCH, DELETE)
- **201 Created** - Resource berhasil dibuat (POST)
- **400 Bad Request** - Validasi gagal atau request tidak valid
- **404 Not Found** - Resource tidak ditemukan
- **500 Internal Server Error** - Error server

### 5. Content Negotiation & Representations ✅
- Response default dalam format JSON
- Header `Content-Type: application/json`
- Struktur response yang konsisten dan terstruktur

### 6. Validation & Error Handling ✅
- Middleware `validateProduct.js` untuk validasi input
- Middleware `errorHandler.js` untuk error handling global
- Pesan error yang jelas dan informatif
- Tidak menggunakan status 200 untuk error

### 7. Discoverability / Documentation-Friendly ✅
- Endpoint mudah ditebak dan konsisten
- Dokumentasi lengkap dengan contoh request/response
- Health check endpoint untuk monitoring status API
- Pattern URL yang konsisten

## Format Response Standar

### Success Response
```json
{
  "success": true,
  "message": "Pesan sukses",
  "data": {} // atau []
}
```

### Error Response
```json
{
  "success": false,
  "message": "Pesan error yang deskriptif"
}
```

## Validasi Input

Field yang wajib diisi pada **POST** dan **PUT**:
- `name` (string) - Nama produk
- `price` (number) - Harga produk

Field opsional:
- `stock` (number) - Stok produk (default: 0)

## Error Handling

API ini menggunakan centralized error handler yang menangani:
- Error validasi input (400)
- Resource not found (404)
- Unexpected errors (500)
- Error tidak menyebabkan aplikasi crash

## Testing dengan Postman

### Import Collection
Silakan import collection Postman atau gunakan endpoint berikut untuk testing manual.

### Test Cases yang Harus Dijalankan
1. ✅ GET all products
2. ✅ GET product by ID (existing)
3. ✅ GET product by ID (non-existing) → 404
4. ✅ POST new product (valid data) → 201
5. ✅ POST new product (without name) → 400
6. ✅ POST new product (without price) → 400
7. ✅ PUT update product (valid data) → 200
8. ✅ PUT update product (without name) → 400
9. ✅ PATCH update product (partial) → 200
10. ✅ DELETE product (existing) → 200
11. ✅ DELETE product (non-existing) → 404
12. ✅ GET /api/health → 200
13. ✅ Simulate 500 error → GET /api/products/crash/test

## Kesulitan yang Ditemui

### 1. Pemahaman PUT vs PATCH
**Masalah:** Awalnya bingung kapan menggunakan PUT dan kapan menggunakan PATCH.

**Solusi:** 
- PUT digunakan untuk update lengkap (semua field wajib)
- PATCH digunakan untuk update sebagian (field opsional)

### 2. Validasi Middleware
**Masalah:** Middleware validasi awalnya tidak berjalan sesuai harapan.

**Solusi:** Memastikan middleware dipanggil sebelum handler dengan urutan yang tepat di routing.

### 3. Error Handling
**Masalah:** Error yang tidak tertangani menyebabkan server crash.

**Solusi:** Implementasi global error handler middleware yang menangkap semua error dan mengembalikan response yang tepat.

### 4. Konsistensi Response
**Masalah:** Format response tidak konsisten antara endpoint.

**Solusi:** Membuat utility function `apiResponse.js` untuk standarisasi format response.

## Pengembangan Selanjutnya

- [ ] Implementasi database (MongoDB/PostgreSQL)
- [ ] Autentikasi dan autorisasi (JWT)
- [ ] Pagination untuk GET all products
- [ ] Filtering dan sorting
- [ ] Rate limiting
- [ ] API versioning
- [ ] Unit testing dan integration testing
- [ ] Swagger/OpenAPI documentation
- [ ] Docker containerization
- [ ] CI/CD pipeline

## Kontribusi

Project ini dibuat untuk keperluan praktikum Web Service Engineering.

## Lisensi

© 2025 - Praktikum Web Service Engineering

---

**Dibuat oleh:** [Lira Anggraini - 230104040207]  
**Dosen Pengampu:** Muhayat, M.IT  
**Mata Kuliah:** Web Service Engineering  
**Praktikum:** Week 6 - RESTful API Best Practices
