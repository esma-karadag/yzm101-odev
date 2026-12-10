# YZM101 - Ödev: Algoritma ve Dokümantasyon

* **Öğrenci Adı Soyadı:** Esma Karadağ
* **Öğrenci Numarası:** 250411112
* **Seçilen Senaryo:** Senaryo B

## 1. Problem Tanımı ve Süreç
Bu sistem, bir öğrencinin dönem içi vize ve final sınav notlarını girdi olarak alır. Vizenin %40'ını ve finalin %60'ını hesaplayarak dönem sonu ağırlıklı ortalamasını bulur. Ortalama 40'ın altındaysa ekrana "Kaldı", 40 ve üzerindeyse harf notu aralığını çıktı olarak verir.

## 2. Sözde Kod (Pseudocode)
```text
BAŞLA
GİRDİ: Vize, Final
Ortalama = (Vize * 0.40) + (Final * 0.60)
EĞER (Ortalama < 40) İSE:
    YAZDIR "Kaldı"
DEĞİLSE:
    YAZDIR "Geçti (Harf Notu Aralığı)"
BİTİR
```

## 3. Akış Şeması (Flowchart)
![Akış Şeması](flowchart.png)

## 4. Kullanılan Araçlar ve Karşılaşılan Zorluklar
* **Akış Şeması Aracı:** draw.io
* **Kısa Değerlendirme:** Akış şemasındaki karar (baklava dilimi) adımlarını doğru oklarla yönlendirirken biraz düşündüm ancak süreci tamamladıktan sonra algoritmanın mantığı çok daha net oturdu.

## 5. Depo Bağlantısı
https://github.com/esma-karadag/yzm101-odev
