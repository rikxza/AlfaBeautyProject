# STATEMENT OF WORK (SoW): DIGITAL ECOSYSTEM TRANSFORMATION

**Client:** PT. Alfa Beauty Cosmetica
**Agency:** [Your Agency Name]
**Date:** January 06, 2026
**Reference:** Blueprint V3.2, DevOps V2.1, FSD V2.1

## 1. EXECUTIVE PREAMBLE

Dokumen ini mendefinisikan ruang lingkup, biaya, dan tata kelola untuk pengembangan **Unified Resilience Model Platform**.
Tujuan strategis proyek ini bukan sekadar membangun *website*, melainkan mengimplementasikan **Sistem Tata Kelola Distribusi Hibrida** yang mengamankan arus kas (Credit Logic), melindungi rantai pasok (SLA Routing), dan meningkatkan retensi mitra (Loyalty Engine).

## 2. SCOPE OF SERVICES (IN-SCOPE)

Berdasarkan *Functional Specification Document (FSD) V2.1*, pekerjaan mencakup:

### A. Core Platform Development

1. **Identity & Access Module:** Pengembangan sistem login bertingkat (Guest, Partner, Agent) dengan protokol keamanan *Impersonation* (Shadow Mode).
2. **Commercial Governance Engine:** Implementasi logika *Credit Heuristics* (Limit Check) dan *Tier-Based Pricing* (Silver/Gold/Platinum).
3. **Loyalty Growth Engine:** Implementasi kalkulasi *Point Multiplier* dan katalog penukaran hadiah (Fixed Redemption).
4. **Supply Chain Middleware:** Implementasi algoritma *SLA Routing* (24-Hour Failover) dan logika *Inventory Buffer*.

### B. Interface & Experience

1. **Public Catalog:** *Headless Catalog* dengan fitur *Retail Deflection* ke Shopee.
2. **Partner Dashboard:** *Inquiry Builder* (Keranjang Belanja B2B) dan Visualisasi Status Kredit.
3. **Agent Assist Interface:** Dashboard khusus Salesman untuk input order atas nama klien.

### C. Infrastructure & DevOps

1. **Cloud Provisioning:** Setup Google Cloud Platform (Cloud Run, SQL, VPC) menggunakan Terraform.
2. **CI/CD Pipelines:** Implementasi *Quality Gates* (SonarQube, Contract Tests) sesuai standar *Arctic Leaf*.

### D. Warranty & Hypercare Period

Periode garansi *bug-fixing* berlaku selama **30 Hari Kalender** setelah tanggal *Go-Live*.

1. **Cakupan:** Perbaikan *Critical* dan *Major Bugs* yang menyimpang dari FSD V2.1.
2. **Respons:** Tim teknis *standby* untuk memastikan stabilitas sistem selama fase adopsi awal.
3. **Pengecualian:** Tidak mencakup penambahan fitur baru atau kesalahan akibat perubahan konfigurasi oleh pihak Klien.

## 3. NEGATIVE SCOPE (OUT-OF-SCOPE)

Untuk mencegah *Scope Creep*, hal-hal berikut **TIDAK** termasuk dalam kontrak ini kecuali melalui *Change Request*:

1. **Perbaikan ERP Legacy:** Kami bertanggung jawab menghubungkan API ke ERP (Integrasi), namun **TIDAK** bertanggung jawab memperbaiki bug/kinerja software ERP/Accounting internal PT. Alfa Beauty.
2. **Konten Kreatif:** Fotografi produk, penulisan artikel SEO, dan pembuatan video edukasi adalah tanggung jawab Klien. Kami hanya menyediakan *placeholder*.
3. **Manajemen Gudang Fisik:** Sistem kami mencatat data stok digital, tidak mengelola operasi fisik gudang (Barcode scanning, Stock opname).
4. **Biaya Pihak Ketiga:** Biaya langganan WhatsApp API (BSP), Server Cloud (GCP/AWS), dan Domain adalah beban langsung Klien.

## 4. PROJECT TIMELINE & MILESTONES

Durasi total proyek diestimasi **16 Minggu** (4 Bulan), dengan *Critical Path* pada integrasi ERP.

| Phase | Activity | Duration | Deliverable |
| --- | --- | --- | --- |
| **Phase 1** | **Discovery & Infra** | Weeks 1-2 | Cloud Setup, ERP Connectivity POC. |
| **Phase 2** | **Backend Core** | Weeks 3-7 | API Swagger, Credit & Pricing Logic. |
| **Phase 3** | **Frontend & Exp.** | Weeks 6-11 | UI Components, Agent Mode, Catalog. |
| **Phase 4** | **UAT & Launch** | Weeks 12-16 | Security Test, UAT Sign-off, Go-Live. |

## 5. COMMERCIAL INVESTMENT (RAB)

Investasi dihitung berdasarkan *Resource Loading* dari WBS V2.0 (Total Effort: 119 Man-Days).

### A. Professional Services Cost

| Component | Resource Allocation | Unit Cost (Est) | Total Investment |
| --- | --- | --- | --- |
| **Backend Engineering** | 42 Man-Days (Senior) | $$Input Rate$$ | Rp XXX.XXX.XXX |
| **Frontend Engineering** | 30 Man-Days (Mid-Senior) | $$Input Rate$$ | Rp XXX.XXX.XXX |
| **DevOps & Infra** | 12 Man-Days (Specialist) | $$Input Rate$$ | Rp XXX.XXX.XXX |
| **QA & Testing** | 15 Man-Days | $$Input Rate$$ | Rp XXX.XXX.XXX |
| **Project Mgmt & Arch.** | 20 Man-Days (Principal) | $$Input Rate$$ | Rp XXX.XXX.XXX |
| **Subtotal Services** |  |  | Rp $$SUM TOTAL$$ |

### B. Change Request (CR) Rate Card

Apabila terdapat permintaan fitur di luar lingkup (Out-of-Scope), biaya akan dihitung berdasarkan *Time & Material* dengan tarif berikut:

- **Engineering Rate:** Rp [Input Rate]/Hour
- **Consultant/Architect Rate:** Rp [Input Rate]/Hour

Setiap CR akan dituangkan dalam *Addendum* terpisah sebelum pengerjaan dimulai.

### C. Managed Services (Opsional - Post Launch)

*Biaya Retainer bulanan untuk maintenance.*

- **Scope:** Server Monitoring, Bug Fixing (Non-Feature), WhatsApp API Maintenance.
- **Investment:** Rp $$Input Retainer$$/Bulan.

## 6. CLIENT DEPENDENCIES & ASSUMPTIONS

Keberhasilan proyek bergantung pada pemenuhan syarat berikut oleh Klien:

1. **ERP Access:** Tim IT PT. Alfa Beauty wajib menyediakan dokumentasi API atau akses Database ERP selambat-lambatnya pada **Minggu ke-1**. Keterlambatan >3 hari akan berdampak pada pergeseran *Go-Live*.
2. **WhatsApp BSP:** Klien telah mendaftarkan akun WhatsApp Business API (WABA) sebelum Minggu ke-4.
3. **Data Cleaning:** Klien bertanggung jawab menyediakan data produk (SKU, Harga, Foto) yang bersih dan terstruktur dalam format CSV/Excel.

## 7. PAYMENT TERMS

Pembayaran dilakukan berdasarkan progres termin (Progress-Based):

1. **Down Payment (30%):** Saat penandatanganan SoW.
2. **Milestone 1 (30%):** Saat Backend Core & API Integrasi selesai (Akhir Phase 2).
3. **Milestone 2 (30%):** Saat Frontend selesai & Siap UAT (Akhir Phase 3).
4. **Retention (10%):** 30 Hari setelah Go-Live atau UAT Sign-off.

## 8. INTELLECTUAL PROPERTY & CONFIDENTIALITY

1. **Kepemilikan Kode:** Setelah pembayaran lunas (100%), Hak Kekayaan Intelektual (IP) atas *Source Code* aplikasi menjadi milik PT. Alfa Beauty Cosmetica. Agency berhak menyimpan *generic libraries* atau *framework* yang digunakan.
2. **Kerahasiaan Data:** Agency wajib menjaga kerahasiaan seluruh data bisnis Klien (termasuk Data Sub-Distributor, Harga Tiering, dan Data Pelanggan) dan tidak akan membagikannya ke pihak ketiga tanpa persetujuan tertulis.

## 9. ACCEPTANCE & SIGN-OFF

Definisi "Project Complete" tercapai apabila:

1. Seluruh fitur pada *Scope of Services* telah berfungsi sesuai FSD V2.1.
2. Tidak terdapat *Critical* atau *High Severity Bugs* yang menghalangi operasional utama.
3. Dokumen teknis (API Documentation & User Manual) telah diserahkan.

Dengan menandatangani dokumen ini, PT. Alfa Beauty Cosmetica menyetujui ruang lingkup dan biaya di atas.

**PT. Alfa Beauty Cosmetica** Nama: __________________

Jabatan: __________________

Tanggal: __________________

$$Your Agency Name$$

Nama: __________________

Jabatan: Solutions Director

Tanggal: __________________