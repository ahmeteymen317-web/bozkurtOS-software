# 🐺 bozkurtOS

**bozkurtOS**, Debian kararlılığı üzerine inşa edilmiş; eski ve düşük donanımlı bilgisayarlara yeniden hayat vermek için tasarlanmış, ultra hafif ve özelleştirilmiş XFCE tabanlı bir Linux dağıtımıdır.

## ✨ Öne Çıkan Özellikler

- **Yüksek Hız ve Düşük Kaynak Tüketimi:** Gereksiz arka plan servislerinden arındırılmış yapısıyla 1 GB – 2 GB RAM'li eski sistemlerde bile akıcı performans sunar.
- **Uçtan Uca Özel Tasarım:** Özel GRUB önyükleyici menüsü, Plymouth açılış animasyonu ve sadeleştirilmiş XFCE masaüstü arayüzü.
- **Kolay Kurulum (Calamares):** Özelleştirilmiş grafik kurulum sihirbazı ile dakikalar içinde kuruluma hazır.
- **Resmi APT Paket Deposu:** GPG imzalı paket deposu sayesinde bozkurtOS temaları ve özel araçları `apt` üzerinden kolayca güncellenir.

## 💻 Sistem Gereksinimleri

| Bileşen | Minimum | Önerilen |
| :--- | :--- | :--- |
| **İşlemci** | 1 GHz 64-bit (x86_64) | 2 GHz Çift Çekirdek ve üzeri |
| **Bellek (RAM)** | 1 GB | 2 GB – 4 GB |
| **Depolama** | 12 GB boş alan | 25 GB+ (SSD önerilir) |

## 📥 İndirme ve Kurulum

1. **[Releases](../../releases)** sayfasından güncel `.iso` kalıbını indirin.
2. İndirdiğiniz dosyanın bütünlüğünü `sha256sum` komutuyla doğrulayın.
3. **Rufus**, **BalenaEtcher** veya **Ventoy** kullanarak ISO dosyasını bir USB belleğe yazdırın.
4. Bilgisayarınızı USB bellekten başlatın ve masaüstündeki **bozkurtOS Kurulumu** simgesine tıklayarak kurulumu tamamlayın.

## 🛠️ Geliştirici Notu

Bu proje açık kaynak felsefesiyle geliştirilmektedir. Hata bildirimleri (Issues) ve katkı önerileri (Pull Requests) her zaman açıktır.