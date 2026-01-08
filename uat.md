# USER ACCEPTANCE TEST (UAT) SCENARIOS

**Project:** Alfabeauty B2B Digital Hub
**Document Type:** Test Script & Sign-off Criteria
**Version:** 1.0

## TUJUAN DOKUMEN

Dokumen ini berfungsi sebagai acuan tunggal untuk menyatakan bahwa sistem **BERHASIL** dibangun. Jika seluruh skenario di bawah ini berstatus **PASS** (Berhasil), maka proyek dianggap selesai (Go-Live) dan pelunasan pembayaran wajib dilakukan.

## 1. SKENARIO AKUN & AKSES (IDENTITY)

| ID | Skenario Pengujian | Langkah Pengujian (Steps) | Ekspektasi Hasil (Expected Result) | Status |
| --- | --- | --- | --- | --- |
| **UAT-01** | **Login Partner** | 1. Masukan email terdaftar  2. Masukan password  3. Klik Login | Masuk ke Dashboard Partner. Nama Toko & Saldo Poin muncul. | $$$$ |
| **UAT-02** | **Cek Harga Tiering** | 1. Login sebagai User Silver  2. Buka Produk A | Harga yang tampil adalah Harga Silver (Bukan Harga Retail). | $$$$ |
| **UAT-03** | **Agent Masquerade** | 1. Login sebagai Salesman  2. Pilih menu "Kelola Klien"  3. Pilih Toko Budi | Tampilan berubah seolah-olah Salesman adalah Toko Budi. | $$$$ |

## 2. SKENARIO ORDER & KREDIT (COMMERCIAL)

| ID | Skenario Pengujian | Langkah Pengujian (Steps) | Ekspektasi Hasil (Expected Result) | Status |
| --- | --- | --- | --- | --- |
| **UAT-04** | **Order Normal (Limit Aman)** | 1. Masukan barang ke keranjang  2. Total order < Sisa Limit  3. Checkout | Tombol "Kirim Order" berwarna Hijau/Aktif. Order terkirim. | $$$$ |
| **UAT-05** | **Order Over Limit** | 1. Masukan barang mahal  2. Total order > Sisa Limit  3. Lihat tombol Checkout | Muncul peringatan "Limit Tidak Cukup". Tombol berubah jadi "Ajukan Approval". | $$$$ |
| **UAT-06** | **Diskon Volume** | 1. Beli Shampoo 12 pcs | Harga satuan otomatis turun (sesuai aturan grosir). | $$$$ |

## 3. SKENARIO LOYALITAS (POIN)

| ID | Skenario Pengujian | Langkah Pengujian (Steps) | Ekspektasi Hasil (Expected Result) | Status |
| --- | --- | --- | --- | --- |
| **UAT-07** | **Estimasi Poin** | 1. Buka halaman produk  2. Lihat label poin | Muncul tulisan "Dapatkan +50 Poin" di kartu produk. | $$$$ |
| **UAT-08** | **Redeem Poin (Potongan)** | 1. Di keranjang, pilih "Gunakan Poin"  2. Masukan 1000 Poin | Total tagihan berkurang Rp 100.000 (sesuai rate). | $$$$ |

## 4. SKENARIO MULTI-BAHASA

| ID | Skenario Pengujian | Langkah Pengujian (Steps) | Ekspektasi Hasil (Expected Result) | Status |
| --- | --- | --- | --- | --- |
| **UAT-09** | **Switch Bahasa** | 1. Klik tombol "EN" di pojok kanan | Seluruh menu dan deskripsi produk berubah jadi Bahasa Inggris. | $$$$ |

**LEMBAR PENGESAHAN (SIGN-OFF)**

Dengan ini menyatakan bahwa pengujian telah dilakukan dan sistem berfungsi sesuai skenario di atas.

**Disetujui Oleh (Client):**
Nama: _**_
Tanggal: _**_

**Diserahkan Oleh (Vendor):** Nama: _**_ Tanggal: _**_