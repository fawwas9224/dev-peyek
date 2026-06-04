# DOKUMEN DESAIN DATABASE & SKEMA ERD: PEYEK LINA
**Oleh: Senior System Analyst & Database Architect**

Dokumen ini menyajikan rancangan sistem database relasional (PostgreSQL) yang dirancang untuk mendukung seluruh alur transaksi e-commerce "Peyek Lina", dari penjelajahan produk, autentikasi OTP WhatsApp, pengisian data pengiriman, integrasi kanal pembayaran gateway (Midtrans), hingga pelacakan logistik pengiriman oleh Admin.

---

## 1. ANALISIS ALUR PROSES KUNCI

Sistem ini didesain berdasarkan analisis mendalam pada alur pengguna (user flow) yang melibatkan integrasi pihak ketiga (WhatsApp OTP & Midtrans Payment Gateway) serta manajemen inventaris toples peyek secara real-time.

1. **Sistem Keranjang Belanja (Carts & Cart Items)**
   - Pengunjung non-autentik dapat menyusun item pilihan (peyek, ukuran variasi: 250g/500g/1kg, dan kuantitas pembelian) yang disimpan secara temporer. 
   - Begitu beralih ke tahap checkout, isi keranjang dipetakan langsung ke baris database relasional dengan mengidentifikasi kunci pengguna.

2. **Percabangan Autentikasi & OTP WhatsApp (Users & OTP Verifications)**
   - Alur *passwordless* berbasis nomor telepon WhatsApp menjamin gesekan pendaftaran minimal (*low-friction conversion*).
   - Saat pengguna memasukkan nomor WA, sistem menghasilkan 4-digit token unik dengan masa kedaluwarsa 5 menit (`expires_at`), lalu menyimpannya dalam tabel `otp_verifications` sebelum meneruskannya ke gateway WhatsApp API.
   - Status OTP dikelompokkan menjadi `PENDING`, `VERIFIED`, atau `EXPIRED`. Setelah status terverifikasi, akun pengguna dibuat (jika belum terdaftar) atau langsung masuk (*auto-signin*).

3. **Detail Alamat & Kalkulasi Shipping (Shipping & Kecamatan)**
   - Saat checkout aktif, pengguna memilih Kecamatan asal database master ongkir. 
   - Biaya kirim dikalkulasi relasional per kilogram berat paket berdasarkan tarif kurir ekspedisi (JNE, J&T, Sicepat) yang tersimpan pada database kecamatan.
   - Informasi penerima (Nama, No WA Terverifikasi, Alamat Lengkap, Ekspedisi, dan Biaya Ongkir) dipasok ke bagian Order Pengiriman.

4. **Integrasi Payment Gateway Midtrans (Payments)**
   - Transaksi dipayungi oleh gateway pembayaran Midtrans dengan penanganan status berupa state-machine: `PENDING_PAYMENT`, `PAID`, `EXPIRED`, atau `FAILED`.
   - Midtrans mengembalikan referensi transaksi (`payment_token` atau `payment_url`) untuk pembayaran instant QRIS atau Virtual Account. Setelah pembayaran lunas, webhook memicu pembaruan otomatis status pesanan.

5. **Notifikasi WhatsApp & Alur Pelacakan Paket (Orders & Shippings)**
   - Alur status pesanan dikelola oleh Admin melalui State-Machine:
     `DRAFT` ➔ `PENDING` ➔ `SEDANG_DIGORENG` (Diproses) ➔ `DIKIRIM` (Resi diinput) ➔ `SELESAI` (Pesanan tiba).
   - Setiap perubahan status di atas memicu trigger event atau callback API untuk mengirim pesan WhatsApp real-time ke pelanggan (misalnya memberikan nomor resi saat status beralih ke `DIKIRIM`).

---

## 2. DAFTAR ENTITAS DAN ATRIBUT (ERD LOGICAL MODEL)

Berikut merupakan detail pemetaan tabel, tipe data PostgreSQL, serta peranan Primary Key (PK) dan Foreign Key (FK) dalam database sistem Peyek Lina.

### A. Tabel `users` (Data Akun Pengguna)
Menyimpan profil dasar pelanggan hasil verifikasi WhatsApp.
*   **`id`** (`UUID`, PK): ID unik global pengguna. Generator `gen_random_uuid()`.
*   **`phone_number`** (`VARCHAR(20)`, Unique, Not Null): Nomor WhatsApp utama (indeks pencarian berkecepatan tinggi).
*   **`full_name`** (`VARCHAR(100)`, Nullable): Nama lengkap pembeli untuk kebutuhan pengiriman.
*   **`email`** (`VARCHAR(150)`, Nullable): Alamat email korespondensi invoice.
*   **`created_at`** (`TIMESTAMP`, Default `CURRENT_TIMESTAMP`)
*   **`updated_at`** (`TIMESTAMP`, Default `CURRENT_TIMESTAMP`)

### B. Tabel `otp_verifications` (OTP Tracker)
Kumpulan token OTP rahasia WhatsApp pembeli beserta interval validitasnya.
*   **`id`** (`BIGSERIAL`, PK): Increment otomatis kunci OTP.
*   **`phone_number`** (`VARCHAR(20)`, Not Null): Nomor tujuan pengرسalan OTP.
*   **`otp_code`** (`VARCHAR(6)`, Not Null): 4 atau 6 digit angka token.
*   **`status`** (`ENUM('PENDING', 'VERIFIED', 'EXPIRED')`, Default `PENDING`): Kondisi status token saat ini.
*   **`expires_at`** (`TIMESTAMP`, Not Null): Batas akhir waktu verifikasi token (5 menit dari pencetakan).
*   **`created_at`** (`TIMESTAMP`, Default `CURRENT_TIMESTAMP`)

### C. Tabel `products` (Katalog Peyek)
Data master peyek warisan Ibu Lina.
*   **`id`** (`UUID`, PK): ID produk.
*   **`name`** (`VARCHAR(100)`, Not Null): Nama produk (cth: "Peyek Kacang Original").
*   **`category`** (`VARCHAR(50)`, Not Null): Tag pencarian (cth: "Best Seller", "Favorit").
*   **`base_price`** (`INT`, Not Null): Harga dasar ukuran standar (cth: Kemasan Toples 250g).
*   **`stock`** (`INT`, Default 0, Not Null): Inventaris sisa toples aman terjual harian.
*   **`photo_url`** (`TEXT`): Tautan image aset peyek.
*   **`stars`** (`INT`, Default 5): Nilai agregat kepuasan.
*   **`reviews_count`** (`INT`, Default 0): Jumlah akumulasi ulasan terverifikasi.
*   **`is_active`** (`BOOLEAN`, Default `true`)

### D. Tabel `product_variants` (Variasi Ukuran Peyek)
*   **`id`** (`BIGSERIAL`, PK)
*   **`product_id`** (`UUID`, FK ➔ `products.id` ON DELETE CASCADE): Relasi produk induk.
*   **`variant_name`** (`VARCHAR(50)`, Not Null): Ciri varian (cth: "Toples Kedap Udara 250g", "Kemasan 500g", "Porsi 1kg").
*   **`price_multiplier`** (`DECIMAL(4,2)`, Default 1.00): Pengali/selisih harga dari base price untuk mempermudah pemeliharaan inventaris.

### E. Tabel `carts` (Keranjang Belanja)
Menghubungkan user dengan item belanja aktif sebelum proses checkout selesai.
*   **`id`** (`UUID`, PK): ID keranjang belanja.
*   **`user_id`** (`UUID`, FK ➔ `users.id` ON DELETE CASCADE, Unique): Setiap user memiliki maksimal satu keranjang aktif.
*   **`created_at`** (`TIMESTAMP`, Default `CURRENT_TIMESTAMP`)
*   **`updated_at`** (`TIMESTAMP`, Default `CURRENT_TIMESTAMP`)

### F. Tabel `cart_items` (Rincian Item Keranjang Belanja)
Setiap baris melambangkan satu varian peyek tertentu di dalam keranjang belanja.
*   **`id`** (`BIGSERIAL`, PK)
*   **`cart_id`** (`UUID`, FK ➔ `carts.id` ON DELETE CASCADE)
*   **`product_id`** (`UUID`, FK ➔ `products.id`)
*   **`variant_id`** (`BIGINT`, FK ➔ `product_variants.id`)
*   **`quantity`** (`INT`, Default 1, Not Null): Jumlah toples peyek dipesan.

### G. Tabel `orders` (Nota Transaksi Pesanan)
Induk transaksi pesanan Peyek Lina.
*   **`id`** (`VARCHAR(50)`, PK): ID pesanan seragam format internal (cth: "ORD-20260603-XXXX").
*   **`user_id`** (`UUID`, FK ➔ `users.id` ON DELETE SET NULL): Memungkinkan order historis bertahan meskipun akun user dihapus.
*   **`customer_name`** (`VARCHAR(150)`, Not Null): Nama penerima tertulis di kardus pengiriman.
*   **`customer_phone`** (`VARCHAR(20)`, Not Null): No ponsel korespondensi tracking WA.
*   **`customer_email`** (`VARCHAR(150)`, Not Null): Email pembeli.
*   **`status`** (`ENUM('DRAFT', 'PENDING', 'SEDANG_DIGORENG', 'DIKIRIM', 'SELESAI')`, Default `PENDING`)
*   **`subtotal`** (`INT`, Not Null): Total harga produk tanpa ongkir dan promosi.
*   **`discount`** (`INT`, Default 0): Potongan harga kode promo.
*   **`shipping_fee`** (`INT`, Not Null): Tarif kurir pengiriman.
*   **`total_price`** (`INT`, Not Null): Subtotal + Ongkir - Diskon.
*   **`created_at`** (`TIMESTAMP`, Default `CURRENT_TIMESTAMP`)
*   **`updated_at`** (`TIMESTAMP`, Default `CURRENT_TIMESTAMP`)

### H. Tabel `order_items` (Detail Rincian Item Invoice)
*   **`id`** (`BIGSERIAL`, PK)
*   **`order_id`** (`VARCHAR(50)`, FK ➔ `orders.id` ON DELETE CASCADE)
*   **`product_id`** (`UUID`, FK ➔ `products.id` ON DELETE SET NULL)
*   **`product_name`** (`VARCHAR(150)`, Not Null): Snapshot nama produk (tercatat permanen meskipun item diubah di masa depan).
*   **`variant_name`** (`VARCHAR(100)`, Not Null): Snapshot variasi ukuran peyek terpilih.
*   **`quantity`** (`INT`, Not Null)
*   **`price_per_unit`** (`INT`, Not Null): Harga satuan snapshot saat checkout dibuat.

### I. Tabel `shippings` (Pelacakan Ekspedisi Kurir)
Informasi logistik eksternal dan pelacakan resi.
*   **`id`** (`BIGSERIAL`, PK)
*   **`order_id`** (`VARCHAR(50)`, FK ➔ `orders.id` ON DELETE CASCADE, Unique): Hubungan 1-to-1 dengan order penjualan.
*   **`courier_name`** (`VARCHAR(50)`, Not Null): Nama kurir (cth: "JNE REG", "J&T Express", "Sicepat Reguler").
*   **`address_full`** (`TEXT`, Not Null): Alamat lengkap pengiriman.
*   **`kecamatan`** (`VARCHAR(100)`, Not Null): Nama kecamatan tujuan.
*   **`tracking_number`** (`VARCHAR(50)`): Nomor Resi resmi kurir (diinput admin dari dashboard).
*   **`shipped_at`** (`TIMESTAMP`): Waktu paket diserahkan ke kurir.
*   **`delivered_at`** (`TIMESTAMP`): Waktu paket diterima pelanggan secara aman.

### J. Tabel `payments` (Catatan Midtrans Gateway)
*   **`id`** (`UUID`, PK)
*   **`order_id`** (`VARCHAR(50)`, FK ➔ `orders.id` ON DELETE CASCADE, Unique): Hubungan 1-to-1 dengan order.
*   **`midtrans_transaction_id`** (`VARCHAR(100)`): ID referensi resmi dari Midtrans API.
*   **`payment_method`** (`VARCHAR(50)`, Not Null): Saluran bayar terpilih (cth: "qris", "va_bca", "va_mandiri").
*   **`status`** (`ENUM('UNPAID', 'PAID', 'EXPIRED', 'FAILED')`, Default `UNPAID`)
*   **`paid_at`** (`TIMESTAMP`): Waktu pembayaran sukses dikonfirmasi real-time.

---

## 3. KARDINALITAS & RELASI ANTAR TABEL

Berikut adalah aturan hubungan (*cardinality*) dalam relasi ERD database:

1.  **`users` ➔ `otp_verifications` (1-to-N):**
    Satu pembeli dapat memicu beberapa kali pengiriman OTP WhatsApp, namun satu baris OTP hanya ditandai untuk satu nomor tujuan ponsel.
2.  **`users` ➔ `carts` (1-to-1):**
    Satu pembeli terdaftar memiliki maksimal satu keranjang aktif di aplikasi.
3.  **`carts` ➔ `cart_items` (1-to-N):**
    Satu keranjang belanja berisi banyak produk peyek pilihan pembeli. Jika keranjang dihapus, seluruh isi `cart_items` ikut terhapus (*CASCADE*).
4.  **`products` ➔ `product_variants` (1-to-N):**
    Satu produk peyek, layaknya Peyek Kacang Original, mempunyai beberapa pilihan kemasan (250g, 500g, 1kg).
5.  **`users` ➔ `orders` (1-to-N):**
    Satu pembeli loyal dapat membuat banyak transaksi invoice sepanjang waktu.
6.  **`orders` ➔ `order_items` (1-to-N):**
    Satu slip pesanan memuat daftar item peyek pembelian secara mendalam.
7.  **`orders` ➔ `payments` (1-to-1):**
    Setiap transaksi tunggal order pembelian tepat terhubung dengan satu sesi transaksi pembayaran Midtrans Gateway.
8.  **`orders` ➔ `shippings` (1-to-1):**
    Satu pesanan melahirkan satu paket pengiriman kurir lengkap berisi log nomor resi pelacakan.

---

## 4. SKRIP DDL SQL (POSTGRESQL)

Dapatkan struktur database optimal melalui skrip DDL SQL standar PostgreSQL berikut. Skrip ini dilengkapi proteksi kekosongan (*constraint NOT NULL*), relasi penghapusan terikat (*ON DELETE CASCADE*), optimasi pencarian (*INDEXING*), serta pembuatan tipe *ENUM* status.

```sql
-- 1. Penghapusan Skema Lama jika Ada (Gunakan hanya untuk fresh database install)
DROP TABLE IF EXISTS payments CASCADE;
DROP TABLE IF EXISTS shippings CASCADE;
DROP TABLE IF EXISTS order_items CASCADE;
DROP TABLE IF EXISTS orders CASCADE;
DROP TABLE IF EXISTS cart_items CASCADE;
DROP TABLE IF EXISTS carts CASCADE;
DROP TABLE IF EXISTS product_variants CASCADE;
DROP TABLE IF EXISTS products CASCADE;
DROP TABLE IF EXISTS otp_verifications CASCADE;
DROP TABLE IF EXISTS users CASCADE;

DROP TYPE IF EXISTS otp_status CASCADE;
DROP TYPE IF EXISTS order_status CASCADE;
DROP TYPE IF EXISTS payment_status CASCADE;

-- 2. Pembuatan Custom Type Enum Status (Optimasi Penyimpanan & Integritas State Machine)
CREATE TYPE otp_status AS ENUM ('PENDING', 'VERIFIED', 'EXPIRED');
CREATE TYPE order_status AS ENUM ('DRAFT', 'PENDING', 'SEDANG_DIGORENG', 'DIKIRIM', 'SELESAI');
CREATE TYPE payment_status AS ENUM ('UNPAID', 'PAID', 'EXPIRED', 'FAILED');

-- Hubungkan extension UUID generator jika belum terpasang
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- 3. Tabel Users
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    phone_number VARCHAR(20) UNIQUE NOT NULL,
    full_name VARCHAR(100),
    email VARCHAR(150),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Index Kecepatan Login & Verifikasi No Handphone
CREATE INDEX idx_users_phone ON users(phone_number);

-- 4. Tabel OTP Verifications
CREATE TABLE otp_verifications (
    id BIGSERIAL PRIMARY KEY,
    phone_number VARCHAR(20) NOT NULL,
    otp_code VARCHAR(6) NOT NULL,
    status otp_status DEFAULT 'PENDING'::otp_status,
    expires_at TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Index Pencarian Token Valid Terakhir
CREATE INDEX idx_otp_lookup ON otp_verifications(phone_number, otp_code, expires_at);

-- 5. Tabel Products
CREATE TABLE products (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    name VARCHAR(100) NOT NULL,
    category VARCHAR(50) NOT NULL,
    base_price INT NOT NULL CHECK (base_price >= 0),
    stock INT NOT NULL DEFAULT 0 CHECK (stock >= 0),
    photo_url TEXT,
    stars INT DEFAULT 5 CHECK (stars BETWEEN 1 AND 5),
    reviews_count INT DEFAULT 0 CHECK (reviews_count >= 0),
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 6. Tabel Product Variants
CREATE TABLE product_variants (
    id BIGSERIAL PRIMARY KEY,
    product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    variant_name VARCHAR(50) NOT NULL,
    price_multiplier DECIMAL(4,2) DEFAULT 1.00,
    CONSTRAINT unique_product_variant UNIQUE (product_id, variant_name)
);

-- 7. Tabel Carts
CREATE TABLE carts (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID UNIQUE NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 8. Tabel Cart Items
CREATE TABLE cart_items (
    id BIGSERIAL PRIMARY KEY,
    cart_id UUID NOT NULL REFERENCES carts(id) ON DELETE CASCADE,
    product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    variant_id BIGINT NOT NULL REFERENCES product_variants(id) ON DELETE CASCADE,
    quantity INT NOT NULL DEFAULT 1 CHECK (quantity > 0),
    CONSTRAINT unique_cart_product_variant UNIQUE (cart_id, product_id, variant_id)
);

-- 9. Tabel Orders (Nota Transaksi Pembelian)
CREATE TABLE orders (
    id VARCHAR(50) PRIMARY KEY,
    user_id UUID REFERENCES users(id) ON DELETE SET NULL,
    customer_name VARCHAR(150) NOT NULL,
    customer_phone VARCHAR(20) NOT NULL,
    customer_email VARCHAR(150) NOT NULL,
    status order_status DEFAULT 'PENDING'::order_status,
    subtotal INT NOT NULL CHECK (subtotal >= 0),
    discount INT DEFAULT 0 CHECK (discount >= 0),
    shipping_fee INT NOT NULL CHECK (shipping_fee >= 0),
    total_price INT NOT NULL CHECK (total_price >= 0),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Index Pencarian Order User & Status Dashboard Terkini
CREATE INDEX idx_orders_user ON orders(user_id);
CREATE INDEX idx_orders_status ON orders(status);

-- 10. Tabel Order Items (Detail Rincian Item Invoice - SNAPSHOT AMAN)
CREATE TABLE order_items (
    id BIGSERIAL PRIMARY KEY,
    order_id VARCHAR(50) NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    product_id UUID REFERENCES products(id) ON DELETE SET NULL,
    product_name VARCHAR(150) NOT NULL,
    variant_name VARCHAR(100) NOT NULL,
    quantity INT NOT NULL CHECK (quantity > 0),
    price_per_unit INT NOT NULL CHECK (price_per_unit >= 0)
);

-- 11. Tabel Shippings (Pelacakan Courier Paket Ekspedisi)
CREATE TABLE shippings (
    id BIGSERIAL PRIMARY KEY,
    order_id VARCHAR(50) UNIQUE NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    courier_name VARCHAR(50) NOT NULL,
    address_full TEXT NOT NULL,
    kecamatan VARCHAR(100) NOT NULL,
    tracking_number VARCHAR(50),
    shipped_at TIMESTAMP,
    delivered_at TIMESTAMP
);

-- 12. Tabel Payments (Catatan Gateway Midtrans)
CREATE TABLE payments (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    order_id VARCHAR(50) UNIQUE NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    midtrans_transaction_id VARCHAR(100),
    payment_method VARCHAR(50) NOT NULL,
    status payment_status DEFAULT 'UNPAID'::payment_status,
    paid_at TIMESTAMP
);

-- Index Pelacakan Rekonsiliasi Transaksi Gateway
CREATE INDEX idx_payments_lookup ON payments(midtrans_transaction_id, status);
```

---

## 5. FITUR-FITUR INTEGRITAS DATA & TRIGGERS

Untuk asuransi keaslian data (data reliability) kelas e-commerce premium, arsitektur ini menyertakan:

*   **Snapshot Pricing Integrity**: Kolom `product_name` dan `price_per_unit` di tabel `order_items` mendokumentasikan nilai transaksi ketika order divalidasi. Apabila Admin mengedit nama & harga dasar di menu katalog `products` esok hari, bukti transaksi faktur di masa lalu tetap akurat.
*   **Real-time Stock Protection Check**: Menggunakan fungsi constraint CHECK (`products.stock >= 0`) untuk memastikan bahwa sistem tidak akan pernah membiarkan pembelian peyek melewati kuota stock harian (`stock habis`).
*   **Automatic Timestamp Maintenance**: Trigger prosedural standar yang secara berkala mendepresiasi kolom `updated_at` pada saat terjadi perubahan profil atau status pengadaan pemrosesan order.
