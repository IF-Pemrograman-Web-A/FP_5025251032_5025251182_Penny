# FP_5025251032_5025251182_Penny

## 1. Deskripsi
PENNY merupakan aplikasi berbasis web yang dirancang untuk membantu pengguna dalam mengelola dan memantau keuangan pribadi. Aplikasi ini membantu pengguna untuk mencatat pemasukan dan pengeluaran, mengelola beberapa dompet, serta memantau kondisi keuangan secara keseluruhan.

Pengguna dapat mengelompokkan transaksi berdasarkan kategori, menyimpan bukti transaksi, dan melihat ringkasan keuangan dalam bentuk angka maupun grafik.

## 2. Fitur
| Fitur | Keterangan |
| --- | --- |
| Autentikasi Pengguna | Pengguna dapat melakukan registrasi dan login untuk mengakses akun masing-masing. |
| Wallets | Pengguna dapat menambahkan, melihat, mengubah, dan menghapus dompet seperti uang tunai, rekening bank, dan e-wallet. |
| Kategori | Pengguna dapat mengelola kategori pemasukan dan pengeluaran. |
| Transaksi | Pengguna dapat mencatat, melihat, mengubah, dan menghapus transaksi pemasukan maupun pengeluaran. |
| Unggah Bukti Transaksi | Pengguna dapat melampirkan foto struk atau bukti transaksi. |
| Dashboard | Menampilkan total saldo, total pemasukan, dan total pengeluaran. |
| Visualisasi Keuangan | Menampilkan grafik pengeluaran berdasarkan kategori serta ringkasan pemasukan dan pengeluaran bulanan. |

## 3. Entity Relationship Diagram (ERD)
#### users
| Atribut | Tipe | Keterangan |
| --- | --- | --- |
| `id` | INT | Primary Key |
| `name` | VARCHAR(100) | Nama pengguna |
| `email` | VARCHAR(150) | Email pengguna (Unique) |
| `password_hash` | VARCHAR(255) | Password yang telah di-hash |
| `api_token` | VARCHAR(64) | Token autentikasi pengguna |
| `created_at` | TIMESTAMP | Waktu akun dibuat |

#### wallets
| Atribut | Tipe | Keterangan |
| --- | --- | --- |
| `id` | INT | Primary Key |
| `user_id` | INT | Foreign Key ke `users.id` |
| `name` | VARCHAR(50) | Nama dompet |
| `type` | ENUM | Jenis dompet: `cash`, `bank`, `e-wallet` |
| `initial_balance` | DECIMAL(15,2) | Saldo awal dompet |

#### categories
| Atribut | Tipe | Keterangan |
| --- | --- | --- |
| `id` | INT | Primary Key |
| `user_id` | INT | Foreign Key ke `users.id` |
| `name` | VARCHAR(50) | Nama kategori |
| `type` | ENUM | Jenis kategori: `income`, `expense` |

#### transactions
| Atribut | Tipe | Keterangan |
| --- | --- | --- |
| `id` | INT | Primary Key |
| `user_id` | INT | Foreign Key ke `users.id` |
| `wallet_id` | INT | Foreign Key ke `wallets.id` |
| `category_id` | INT | Foreign Key ke `categories.id` |
| `type` | ENUM | Jenis transaksi: `income`, `expense` |
| `amount` | DECIMAL(15,2) | Nominal transaksi |
| `description` | VARCHAR(255) | Deskripsi transaksi |
| `transaction_date` | DATE | Tanggal transaksi |
| `receipt_path` | VARCHAR(255) | Lokasi penyimpanan foto bukti transaksi |
| `created_at` | TIMESTAMP | Waktu transaksi dibuat |

```mermaid
erDiagram
    USERS ||--o{ WALLETS : memiliki
    USERS ||--o{ CATEGORIES : memiliki
    USERS ||--o{ TRANSACTIONS : mencatat
    WALLETS ||--o{ TRANSACTIONS : digunakan
    CATEGORIES ||--o{ TRANSACTIONS : mengelompokkan

    USERS {
        int id PK
        varchar name
        varchar email UK
        varchar password_hash
        varchar api_token
        timestamp created_at
    }

    WALLETS {
        int id PK
        int user_id FK
        varchar name
        enum type
        decimal initial_balance
    }

    CATEGORIES {
        int id PK
        int user_id FK
        varchar name
        enum type
    }

    TRANSACTIONS {
        int id PK
        int user_id FK
        int wallet_id FK
        int category_id FK
        enum type
        decimal amount
        varchar description
        date transaction_date
        varchar receipt_path
        timestamp created_at
    }
```

## 4. Endpoint API
#### Autentikasi
| Metode | Endpoint | Deskripsi |
| --- | --- | --- |
| POST | `/api/auth/register.php` | Mendaftarkan akun pengguna baru. |
| POST | `/api/auth/login.php` | Melakukan login dan menghasilkan token. |
| POST | `/api/auth/logout.php` | Melakukan logout. |

#### Wallets
| Metode | Endpoint | Deskripsi |
| --- | --- | --- |
| GET | `/api/wallets/read.php` | Mengambil seluruh data dompet beserta saldo saat ini. |
| POST | `/api/wallets/create.php` | Menambahkan dompet baru. |
| PUT | `/api/wallets/update.php?id={id}` | Mengubah informasi dompet. |
| DELETE | `/api/wallets/delete.php?id={id}` | Menghapus dompet. |

#### Kategori
| Metode | Endpoint | Deskripsi |
| --- | --- | --- |
| GET | `/api/categories/read.php` | Mengambil seluruh kategori pengguna. |
| POST | `/api/categories/create.php` | Menambahkan kategori baru. |
| PUT | `/api/categories/update.php?id={id}` | Mengubah informasi kategori. |
| DELETE | `/api/categories/delete.php?id={id}` | Menghapus kategori. |

#### Transaksi
| Metode | Endpoint | Deskripsi |
| --- | --- | --- |
| GET | `/api/transactions/read.php` | Mengambil seluruh data transaksi. |
| POST | `/api/transactions/create.php` | Menambahkan transaksi baru. |
| POST | `/api/transactions/update.php?id={id}` | Mengubah data transaksi. |
| DELETE | `/api/transactions/delete.php?id={id}` | Menghapus transaksi. |

#### Dashboard
| Metode | Endpoint | Deskripsi |
| --- | --- | --- |
| GET | `/api/dashboard/summary.php` | Mengambil ringkasan keuangan dan data grafik. |

## 5. Penggunaan AI
| No. | Penggunaan | Keterangan | Contoh Prompt |
| --- | --- | --- | --- |
| 1 | Frontend Development | Membantu menyusun struktur file apa saja yang dibutuhkan untuk halaman aplikasi. | "Aku akan membuat frontend web Penny, file apa saja yang dibutuhkan?" (disertai struktur backend dan deskripsi web) |
| 2 | Backend Development | Membantu memberi pencerahan terkait kebingungan tentang database ataupun cara kerja token auth | "Kalau user dihapus, kutaruh ON DELETE CASCADE biar datanya bisa ikut kehapus. Dampaknya apa kalau dipake di tabel transaction?" |
| 3 | Debugging | Membantu menganalisis error yang terjadi. | "Ketika dites oleh teman saya terjadi error seperti berikut (keterangan error), apa yang salah dari kode?" |
| 4 | Memahami penggunaan PWA | Membantu memahami penggunaan PWA pada web Penny. | "File apa saja yang menggunakan PWA?" |
| 5 | Chart.js | Memahami penggunaan chart.js. | "Chart.js digunakan untuk apa? Apakah hanya ada di dashboard? Apakah perlu dibuat sebagai file terpisah?" |
| 6 | Deployment | Membantu next step setelah domain aktif | (https://share.gemini.google/oSCdhUChS217) |

| | |
| --- | --- |
| URL Web | (https://penny.freedev.app) |
| Video demo | https://youtu.be/9mXErrvM-rU |
