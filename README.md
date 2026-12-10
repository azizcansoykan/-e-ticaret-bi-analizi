# E-Ticaret Satış ve Kârlılık Analizi

## Proje Hakkında

Bu projede, örnek bir e-ticaret işletmesinin satış, müşteri, ürün, kârlılık ve iade verileri Microsoft SQL Server ve Power BI kullanılarak analiz edilmiştir.

Projenin amacı, ilişkisel veritabanı oluşturma, SQL sorgulama, veri modelleme, DAX hesaplamaları ve interaktif raporlama becerilerini uygulamalı olarak göstermektir.


## Kullanılan Teknolojiler

- Microsoft SQL Server (T-SQL)
- SQL Server Management Studio (SSMS)
- Microsoft Power BI
- DAX


## Veri Modeli

Veritabanı altı temel tablodan oluşmaktadır:

- Musteriler
- Siparisler
- SiparisDetaylari
- Urunler
- Kategoriler
- Iadeler

Ayrıca ürün satış performansını incelemek amacıyla bir SQL VIEW oluşturulmuştur.

## Power BI Rapor Sayfaları

### 1. Satış Performansı

- Toplam ve net ciro analizi
- Kategorilere göre satışlar
- Aylık satış performansı
- Müşteri bazlı satış analizi

### 2. Kârlılık ve İade Analizi

- Ürün bazında brüt kâr
- İade tutarı ve iade oranı
- İade sonrası kâr ve kâr marjı
- Sipariş durumları ve teslimat oranı

Örnek Veri Seti Sonuçları

Gösterge

Proje Dosyaları

E_Ticaret_BI.sql: Veritabanı yapısı, ilişkiler ve örnek veriler.

E_Ticaret_BI_Dashboard.pbix: Power BI analiz raporu.

Not

Bu proje eğitim ve portföy amacıyla hazırlanmış, kurgusal veriler içeren bir çalışmadır. Gerçek müşteri verileri kullanılmamıştır.



## Dashboard Ekran Görüntüleri

### 1. Satış Performansı

![Satış Performansı](screenshots/01_Satis_Performansi.png)

### 2. Kârlılık ve İade Analizi

![Kârlılık ve İade Analizi](screenshots/02_Karlilik_Iade_Analizi.png)

