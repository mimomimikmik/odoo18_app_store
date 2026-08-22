# 🏪 Odoo 18 App Store

**Koleksi Modul Kustom untuk Odoo 18**

Repositori ini berisi modul-modul kustom yang saya kembangkan untuk berbagai kebutuhan bisnis di Odoo 18. Setiap modul dirancang untuk meningkatkan efisiensi, keamanan, dan fleksibilitas sistem ERP.

---

## 📦 Daftar Modul

| Modul | Fungsi | Status |
|-------|--------|--------|
| **project_task_access** | Membatasi akses user ke project dan task tertentu | ✅ Stabil |
| **task_stage_restriction** | Mengatur hak akses berdasarkan tahapan/stage task | ✅ Stabil |

---

## 🔧 Modul 1: project_task_access

### Deskripsi
Modul ini menambahkan fitur **restriksi akses user** terhadap project dan task di Odoo.

### Fitur
- ✅ Batasi user hanya bisa melihat project tertentu
- ✅ Batasi user hanya bisa melihat task tertentu
- ✅ Integrasi dengan security group Odoo
- ✅ Mudah dikonfigurasi melalui pengaturan user

### Instalasi
1. Copy folder `project_task_access` ke direktori `addons` Odoo Anda
2. Update daftar aplikasi: `Apps → Update Apps List`
3. Cari modul `project_task_access` dan Install

---

## 🔧 Modul 2: task_stage_restriction

### Deskripsi
Modul ini memberikan kontrol lebih detail terhadap akses task berdasarkan **tahapan/stage**-nya.

### Fitur
- ✅ Restriksi akses berdasarkan stage task (misal: hanya user tertentu yang bisa melihat task di stage "Done")
- ✅ Konfigurasi per project atau global
- ✅ Mendukung workflow approval

### Instalasi
1. Copy folder `task_stage_restriction` ke direktori `addons` Odoo Anda
2. Update daftar aplikasi: `Apps → Update Apps List`
3. Cari modul `task_stage_restriction` dan Install

---

## 🛠️ Teknologi yang Digunakan

![Odoo 18](https://img.shields.io/badge/Odoo-18-714B67?style=flat&logo=odoo)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat&logo=python)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-316192?style=flat&logo=postgresql)
![XML](https://img.shields.io/badge/XML-QWeb-orange?style=flat)

---

## 📚 Dokumentasi Lebih Lanjut

Untuk setiap modul, dokumentasi detail tersedia di dalam folder masing-masing (`README.md` di setiap subfolder).

---

## 📫 Kontak & Konsultasi

**Helmi Ananda Putra**  
Odoo Developer & ERP Specialist  
📧 momoninoperta@gmail.com  
📱 0812 1578 3267

Butuh modul Odoo kustom untuk bisnis Anda? Saya siap membantu!

---

## 📄 Lisensi

Semua modul dalam repositori ini dilisensikan di bawah **LGPL-3**, kecuali disebutkan lain.

---

## 🙏 Terima Kasih

Terinspirasi dari komunitas [Odoo Community Association (OCA)](https://github.com/OCA).
