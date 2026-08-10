# İlan Takip Sistemi — Mimari & Mühendislik Notları (Portfolyo)

![status](https://img.shields.io/badge/durum-production'da%20çalışıyor-brightgreen)
![tech](https://img.shields.io/badge/stack-Python%20%7C%20Playwright%20%7C%20SQLite%20%7C%20Docker%20%7C%20Ansible-blue)
![tests](https://img.shields.io/badge/tests-319%20passed-success)

> **Not:** Bu repo, kişisel bir üretim projesinin **mimarisini ve mühendislik
> kararlarını** anlatan bir portfolyo dokümanıdır. Kaynak kod ve hedeflenen
> web sitesi ile ilgili detaylar (URL yapısı, seçiciler, filtre parametreleri)
> özel tutulmaktadır — bu içerikler, ilgili sitenin kullanım şartlarını
> gözeterek herkese açık paylaşılmamaktadır. Proje şu anda kendi sunucumda
> canlı olarak çalışıyor.

---

## Ne Yapıyor?

Belirli bir ilan/arama profilini periyodik olarak (yaklaşık her 5 saatte bir)
kontrol eden, **tek seferlik process** olarak çalışan kişisel bir izleme
sistemi. Yeni bir sonuç bulunduğunda Telegram üzerinden bildirim gönderiyor.

Odak noktası "bir scraper yazmak" değil, **güvenilirlik, veri bütünlüğü ve
operasyonel disiplin**: sistem hatalı/beklenmedik bir sayfa yapısıyla
karşılaştığında sessizce yanlış veri üretmek yerine **açıkça durup
raporlamayı** (fail-closed) tercih ediyor.

## Neden Bu Proje Portfolyo Değeri Taşıyor?

Basit bir "aç-tara-bildir" scriptinden ziyade, production disiplinine sahip
küçük bir sistem kurmayı hedefledim:

- **Atomik veri bütünlüğü** — tek bir taramanın tüm yan etkileri (yeni kayıt,
  eşleşme, bildirim kuyruğu, durum güncellemesi) tek transaction içinde ya
  hep ya hiç uygulanıyor.
- **Fail-closed tasarım** — beklenmeyen sayfa yapısı, engelleme (challenge/
  rate-limit) veya tutarsız veri durumunda sistem asla "tahmin" etmiyor;
  taramayı iptal edip nedenini güvenli şekilde logluyor.
- **Gerçek deployment disiplini** — Docker ile paketleme, Ansible ile
  idempotent kurulum, systemd timer ile zamanlama. "Çalışıyor" ile
  "production'da güvenilir çalışıyor" arasındaki farkı kapatmaya çalıştım.
- **Kapsamlı test disiplini** — 300'ün üzerinde offline test; gerçek ağ
  isteği gerektiren testler bilinçli olarak `opt-in` (varsayılan atlanır).

---

## Mimari

```mermaid
flowchart TD
    TIMER[systemd timer<br/>~5 saatte bir + jitter] --> RUN[Tek seferlik container]
    RUN --> BROWSER[Headless tarayıcı<br/>sayfa yükleme + doğrulama]
    BROWSER --> DETECT{Engelleme / challenge<br/>tespiti}
    DETECT -->|Tespit edildi| SAFE_STOP[Güvenli durdurma<br/>+ audit kaydı]
    DETECT -->|Temiz| PARSE[Fail-closed parser]
    PARSE -->|Tutarsız yapı| SAFE_STOP
    PARSE -->|Geçerli sonuç| DB[(SQLite<br/>tek transaction)]
    DB --> NOTIFY[Bildirim kuyruğu]
    NOTIFY --> TG[Telegram]
    SAFE_STOP --> AUDIT[(Ayrı audit transaction)]
    AUDIT -->|Ardışık hata eşiği| ALERT[Telegram alarm]

    style DB fill:#2b6cb0,color:#fff
    style SAFE_STOP fill:#9b2c2c,color:#fff
    style TG fill:#38a169,color:#fff
```

Daha ayrıntılı anlatım: [`docs/architecture.md`](docs/architecture.md)

## Teknoloji Seçimleri

| Katman | Araç | Neden |
|--------|------|-------|
| Tarayıcı otomasyonu | **Playwright (Chromium)** | Gerçek tarayıcı motoru, JS-render edilen içerik ve görünür durum bekleme desteği |
| Veri katmanı | **SQLite (WAL modu)** | Tek-node kişisel proje için yeterli, dosya tabanlı, transaction/kilit garantileri güçlü |
| Bildirim | **Telegram Bot API** | Basit, güvenilir, push-notification altyapısı kurmaya gerek yok |
| Paketleme | **Docker** | Chromium bağımlılıklarını izole etmek, tekrarlanabilir build |
| Kurulum otomasyonu | **Ansible** | Idempotent deployment; iki kez çalıştırılınca ikinci seferde `changed=0` |
| Zamanlama | **systemd oneshot + timer** | Sürekli çalışan bir daemon yerine, öngörülebilir tek seferlik process modeli |

## Öne Çıkan Mühendislik Kararları

### 1. Fail-closed, "en iyi tahmin" değil

Sayfa yapısı beklenenden farklıysa (örn. çelişkili veri, tanınmayan HTML
bloğu, engelleme sayfası) sistem asla eksik/varsayımsal veriyle devam etmiyor.
Hata güvenli bir kodla (`PARSE_ERROR`, `HTTP_BLOCKED` gibi) loglanıyor ve
tarama o çalıştırma için iptal ediliyor.

### 2. Transaction sınırları net ayrılmış

- Başarılı bir tarama: yeni kayıtlar + eşleşmeler + bildirim kuyruğu + durum
  güncellemesi **tek transaction**.
- Başarısız bir tarama: domain verisi rollback edilir, ama "bu tarama
  başarısız oldu" audit kaydı **ayrı bir transaction ile mutlaka** yazılır.
- Bildirim gönderimi (dış sistem çağrısı) hiçbir zaman veritabanı transaction'ı
  açıkken yapılmıyor.

### 3. At-least-once bildirim, açıkça kabul edilmiş bir trade-off

Bildirim API'sinin idempotency garantisi olmadığından, süreç bir bildirim
gönderdikten hemen sonra çökerse aynı bildirim bir daha denenebilir. Bu,
"exactly-once" gibi göstermek yerine bilinçli olarak **at-least-once**
davranışı olarak belgelenmiş ve kabul edilmiştir — dağıtık sistemlerde bu tür
trade-off'ları gizlemek yerine açıkça yönetmek gerektiğine inanıyorum.

### 4. Deployment = kod, "elle kurulum" değil

Ansible rolü uygulamayı, Docker imajını, kalıcı volume'ü ve systemd
unit'lerini idempotent şekilde kuruyor. Kabul kriterim: rol art arda iki kez
çalıştırıldığında ikinci çalıştırma `changed=0` üretmeli — yani sistem gerçek
anlamda "istenen duruma" ulaşmış olmalı.

### 5. Güvenlik/gizlilik sınırları baştan tanımlı

- Engelleme mekanizmalarını aşmaya çalışmıyor; engellenirse duruyor ve
  raporluyor.
- Kişisel veri (isim, telefon, adres) toplamıyor.
- Secret'lar (bot token, chat ID) hiçbir log/diagnostic çıktısında yer almıyor.
- Diagnostic dosyaları yalnızca güvenli metadata (hata kodu, zamanlama,
  HTML boyutu/hash'i) içeriyor — ham sayfa içeriği asla saklanmıyor.

## Test Yaklaşımı

- **319 geçen, 10 bilinçli atlanan test** (gerçek ağ isteği gerektirenler
  varsayılan olarak atlanıyor, yalnızca açık `opt-in` env değişkeniyle
  çalıştırılabiliyor).
- Katmanlar ayrı test dosyalarında: config doğrulama, veritabanı/transaction,
  parser (fail-closed matris dahil), tarayıcı entegrasyonu, bildirim
  dispatcher, Docker/Compose config, systemd unit doğrulama, Ansible
  idempotency kabulü.
- Gerçek dış sistem çağrısı gerektiren testler (canlı Telegram mesajı, canlı
  tarayıcı navigasyonu) her zaman açık kullanıcı onayı gerektiren ayrı bir
  kategori olarak tutuluyor — CI/varsayılan test koşusunun bir parçası değil.

Daha fazla detay: [`docs/engineering-decisions.md`](docs/engineering-decisions.md)

## Durum

Proje şu anda kendi sunucumda systemd timer ile otonom olarak çalışıyor;
Ansible ile kurulmuş, Docker container içinde izole şekilde execute ediliyor.

---

*Bu doküman, projenin özel kalan kaynak koduna referans olmadan mimariyi ve
kararları anlatmak amacıyla hazırlanmıştır.*
