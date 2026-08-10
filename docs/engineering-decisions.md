← [README'ye dön](../README.md)

# Mühendislik Kararları ve Öğrenilen Dersler

Bu doküman, geliştirme sürecinde karşılaşılan gerçek sorunları ve alınan
kararları, hedef sistemin özel detaylarını ifşa etmeden anlatır.

## 1. "Toplam sayı ile işlenen sayı eşleşmiyor" bir hata mıdır?

Sistem, tek sayfa üzerinden çalışacak şekilde kapsamı bilinçli olarak dar
tuttu. Kaynağın raporladığı toplam sonuç sayısı ile işlenen sonuç sayısı
arasında fark olması **beklenen bir durumdur**, hata değildir — bu yalnızca
bilgilendirme amaçlı loglanır. Gerçek hata, veri **tutarsızlığı**
durumlarında (çelişkili kimlikler, bozuk sayfalama, beklenmeyen yapı)
tetiklenir. Bu ayrımı net çizmek, "her farkı hata say" gibi gürültülü ve
güvenilmez bir alarm sistemine düşmeyi engelledi.

## 2. Engelleme tespiti her zaman önce çalışmalı

İçerik ayrıştırma mantığından önce, sayfanın bir engelleme/challenge
göstergesi taşıyıp taşımadığı kontrol ediliyor. Bu sıralama olmasaydı, bir
engelleme sayfası yanlışlıkla "sıfır sonuç" ya da "bozuk veri" olarak
yorumlanabilirdi — ikisi de yanlış ve yanıltıcı sonuçlar doğururdu.

## 3. Rollback ile audit'i karıştırmamak

İlk tasarımda hata durumunda her şeyin tek transaction'da rollback olması
düşünülebilirdi — ama bu, "neden başarısız olduğu" bilgisini de kaybetmek
anlamına gelirdi. Çözüm: domain verisi (yeni kayıtlar vs.) rollback edilir,
ama "bu çalıştırma başarısız oldu, sebep şu" audit kaydı **ayrı, bağımsız bir
transaction ile her zaman commit edilir.**

## 4. Bildirim gönderimini veritabanı transaction'ından ayırmak

Dış bir API çağrısı (bildirim gönderimi) asla açık bir veritabanı
transaction'ı sırasında yapılmıyor. Ağ çağrıları yavaş ve öngörülemez
olabilir; bunları transaction içinde tutmak kilit sürelerini uzatır ve
eşzamanlılık sorunlarına yol açabilirdi.

## 5. "Yeniden deneme" her hatada doğru değildir

Yeniden deneme mantığı yalnızca geçici/altyapısal hatalarda (ağ zaman aşımı,
belirli geçici sunucu hataları) uygulanıyor. Engelleme sinyalleri veya veri
tutarsızlığı hataları **asla** yeniden denenmiyor — çünkü bu tür hatalarda
tekrar denemek sorunu çözmez, yalnızca hedef sisteme gereksiz ek yük bindirir.

## 6. Idempotent deployment'ı test etmenin somut yolu

"Idempotent" demek kolay, kanıtlamak başka. Kabul kriteri olarak şunu
belirledim: kurulum otomasyonu **art arda iki kez** çalıştırılacak ve ikinci
çalıştırmanın hiçbir değişiklik yapmaması (`changed=0`) bekleniyor. Bu basit
ama güçlü bir test — "gerçekten istenen duruma ulaştık mı" sorusuna nesnel bir
cevap veriyor.

## 7. Gerçek dış sistem testlerini varsayılan test koşusundan ayırmak

Gerçek bir dış siteye istek atan veya gerçek bir bildirim gönderen testler,
varsayılan test paketinin **dışında** tutuldu ve yalnızca açık, bilinçli bir
onay bayrağıyla çalıştırılabilir hale getirildi. Bu, hem hedef sisteme
gereksiz yük bindirmemeyi hem de "yanlışlıkla gerçek bir mesaj/istek
gönderme" riskini ortadan kaldırdı.

## 8. Kapsamı dar tutmanın değeri

Proje bilinçli olarak dar bir kapsamda tutuldu: tek arama profili, tek sayfa,
web paneli yok, çoklu kullanıcı yok. Bu, "her şeyi yapabilen ama hiçbir şeyi
sağlam yapamayan" bir sistem yerine, **dar bir alanda gerçekten güvenilir**
bir sistem ortaya çıkardı. Kapsam genişletmesi (çoklu profil, backup
otomasyonu vb.) ayrı, kontrollü aşamalar olarak planlandı.
