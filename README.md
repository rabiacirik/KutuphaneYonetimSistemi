# 📚 Kütüphane Yönetim Sistemi (PHP)

Bu proje, **PHP**, **MySQL**, **HTML/CSS** kullanılarak geliştirilmiş, **rol tabanlı** bir **Kütüphane Yönetim Sistemi**dir. Sistem; **Admin**, **Personel (Staff)** ve **Öğrenci (Student)** rollerini destekleyerek kütüphane işlemlerinin düzenli ve güvenli bir şekilde yürütülmesini amaçlar.

---

## 🚀 Özellikler

### 👤 Kullanıcı Girişi (Authentication)

* Güvenli giriş sistemi
* Rol tabanlı yetkilendirme (Admin / Personel / Öğrenci)
* Oturum (Session) yönetimi

### 📘 Kitap Yönetimi

* Tüm kitapları görüntüleme
* Kitap ekleme, güncelleme ve yönetme (Admin / Personel)
* Kitap durumunu ve müsaitliğini takip etme

### 🧑‍💼 Roller ve Yetkiler

**Admin**

* Kullanıcı yönetimi
* Kitaplar üzerinde tam yetki
* Admin paneline erişim

**Personel (Staff)**

* Kitap yönetimi
* Kitap durumlarını güncelleme
* Personel paneli

**Öğrenci (Student)**

* Mevcut kitapları görüntüleme
* Kendi ödünç durumunu kontrol etme

### 🎨 Arayüz (UI)

* Sade ve anlaşılır tasarım
* Ortak header ve footer yapısı
* Özel CSS stilleri

---

## 🗂️ Proje Yapısı

```
📁 kutuphane/
│── index.php
│
├── 📁 auth/           # Giriş ve yetkilendirme işlemleri
├── 📁 admin/          # Admin paneli ve işlemleri
├── 📁 staff/          # Personel paneli ve kitap yönetimi
├── 📁 student/        # Öğrenci paneli
├── 📁 config/         # Veritabanı yapılandırması
├── 📁 assets/
│   └── 📁 css/
│       └── style.css
```

---

## 🛠️ Kullanılan Teknolojiler

* **PHP**
* **MySQL**
* **HTML5 / CSS3**
* **Apache (XAMPP / MAMP)**

---

## ⚙️ Kurulum ve Çalıştırma

1. Projeyi klonlayın:

   ```bash
   git clone https://github.com/kullanici-adi/kutuphane-yonetim-sistemi.git
   ```

2. Projeyi yerel sunucu klasörüne taşıyın:

   * XAMPP → `htdocs/`
   * MAMP → `htdocs/`

3. MySQL veritabanını oluşturun:

   ```sql
   CREATE DATABASE kutuphane;
   ```

4. (Varsa) SQL dosyasını içe aktarın.

5. Veritabanı bağlantısını ayarlayın:

   * `config` klasörü içindeki ilgili dosyayı düzenleyin.

6. Apache ve MySQL servislerini başlatın ve tarayıcıdan açın:

   ```
   http://localhost/kutuphane
   ```

---

## 🔐 Örnek Roller

| Rol      | Yetki                   |
| -------- | ----------------------- |
| Admin    | Tam yetki               |
| Personel | Kitap ve durum yönetimi |
| Öğrenci  | Sadece görüntüleme      |

---
