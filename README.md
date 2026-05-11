# TechLog - Yeni Nesil Teknik Servis ve Donanım Takip Platformu

## 🚀 Proje Hakkında
TechLog, IT süreçlerini dijital ortama taşıyarak arıza takibi, stok yönetimi ve kullanıcı iletişimini tek bir platformda toplayan web tabanlı bir yönetim sistemidir. Sistem; IT ekiplerinin müdahale sürelerini kısaltmayı, hata yönetimini sistematik bir yapıya oturtmayı ve kaynak kullanımını optimize etmeyi hedeflemektedir.

## 👥 Ekip Üyeleri
| No | Ad Soyad | Üstlenilen Görevler |
| :--- | :--- | :--- |
| 1 | **Çağatay Özsu** | Proje kapsamı ve hedefleri, HTML şablon ve CSS yapısı, iletişim formu, sunum hazırlama |
| 2 | **Arda Coşkun** | Jira/Miro kurulumu, site haritası, wireframe tasarımı, JavaScript etkileşimler, hata giderme |
| 3 | **Umut Kadir Taşkırmaz** | Anasayfa HTML/CSS kodlaması, PHP routing kurulumu, veritabanı şeması, admin paneli |
| 4 | **Emirhan Öz** | Gereksinim analizi, renk paleti ve UI tasarımı, responsive düzenlemeler, proje raporu |

## 🛠 Teknoloji Stack
- **Frontend:** HTML5, CSS3, JavaScript
- **Backend:** PHP 8.x
- **Veritabanı:** MySQL 8
- **Geliştirme Ortamı:** XAMPP, Visual Studio Code

## ⚙️ Kurulum Adımları
1. **XAMPP** kurulumunu yapın ve Apache/MySQL servislerini başlatın.
2. Projeyi `htdocs` klasörüne klonlayın.
3. `phpMyAdmin` üzerinden `techlog_db` adında bir veritabanı oluşturun ve `techlog_db.sql` dosyasını içe aktarın.
4. `config/db.php` dosyasındaki veritabanı ayarlarını şu şekilde güncelleyin:
   - `$host = "localhost";`
   - `$dbname = "techlog_db";`
   - `$username = "root";`
   - `$password = "";`
5. Tarayıcıdan `http://localhost/techlog` adresine giderek uygulamayı çalıştırın.

## 🌿 Git Dal (Branch) Stratejisi
- **main:** Yalnızca test edilmiş çalışan kod bu dalda tutulur (Stabil/Teslim).
- **develop:** Tüm özellikler bu dal üzerinden birleştirilir (Aktif Geliştirme).
- **feature/isim:** Ekip üyelerinin bireysel geliştirme dalları (feature/cagatay, feature/arda, feature/umut, feature/emirhan).
