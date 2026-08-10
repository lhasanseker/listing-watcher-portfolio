← [README'ye dön](../README.md)

# Mimari Detayları

## Çalışma Modeli: Sürekli Daemon Değil, Tek Seferlik Process

Klasik bir "arka planda sürekli çalışan servis" yerine, her tetiklenmede
başlayıp işini bitirip kapanan bir process modeli seçildi:

```mermaid
sequenceDiagram
    participant Timer as systemd timer
    participant Proc as Container/Process
    participant Browser as Tarayıcı
    participant DB as SQLite
    participant TG as Telegram

    Timer->>Proc: tetikle (~5s + jitter)
    Proc->>DB: bekleyen eski bildirimleri gönder
    Proc->>Browser: sayfayı yükle ve doğrula
    Browser-->>Proc: sonuç / engelleme sinyali
    alt Temiz sonuç
        Proc->>DB: tek transaction: veri + eşleşme + kuyruk + durum
        Proc->>TG: yeni bildirimleri gönder
    else Engelleme / hata
        Proc->>DB: ayrı transaction: audit kaydı
        Proc->>TG: (eşik aşıldıysa) alarm gönder
    end
    Proc->>Proc: process sonlanır
```

**Neden bu model?**

- Sürekli çalışan bir daemon, kaynak sızıntısı (memory leak, tarayıcı
  handle'ları) birikimine daha açık.
- Tek seferlik process, her çalıştırmada temiz bir durumdan başlıyor —
  debugging ve reasoning çok daha kolay.
- systemd'nin kendi zamanlama ve eşzamanlılık garantileri (aynı unit'in
  paralel ikinci instance'ı başlamaz) kullanıldığı için ayrı bir lock dosyası
  mekanizması yazmaya gerek kalmadı.

## Veri Modeli Prensipleri

- **Global kayıt havuzu + profil bazlı eşleşme ayrımı.** Bir kaydın "daha önce
  görülüp görülmediği" kararı, global varlığına değil, **o spesifik arama
  profiliyle olan eşleşme geçmişine** bakılarak veriliyor. Bu, ileride birden
  fazla arama profili eklense bile her profilin kendi "yeni" tanımına sahip
  olmasını sağlıyor.
- **Idempotent upsert.** Aynı kayıt tekrar görüldüğünde veriler güncellenir
  ama "ilk görülme" zaman damgası geriye alınmaz.
- **Audit her zaman yazılır.** Başarılı ya da başarısız, her tarama denemesi
  bir iz bırakır — sessizce kaybolan bir çalıştırma olmaz.

## Güvenlik Katmanları

| Katman | Uygulama |
|--------|----------|
| Secret yönetimi | Runtime secret'lar (`.env`) `.gitignore`/`.dockerignore` dışında; Ansible tarafında Vault ile şifrelenmiş |
| Container izolasyonu | Non-root kullanıcı, read-only root filesystem, sınırlı `tmpfs`, kaynak limitleri (CPU/RAM/PID) |
| Ağ erişimi | Firewall kuralı açan/inbound port açan hiçbir otomasyon adımı yok |
| Diagnostic hijyeni | Hata teşhis dosyaları yalnızca güvenli metadata içerir, ham içerik saklanmaz |
| Log hijyeni | Token/chat ID gibi değerler hiçbir repr/log çıktısında görünmez |

## Dağıtım (Deployment) Akışı

```mermaid
flowchart LR
    DEV[Geliştirme] -->|Ansible Vault + rol| TARGET[Hedef Sunucu]
    TARGET --> BUILD[Docker image build]
    TARGET --> VOLUME[Kalıcı named volume]
    TARGET --> UNIT[systemd service + timer<br/>0644 izin]
    UNIT -->|enable + start| RUNNING[Otonom çalışma]
```

Ansible rolü iki kez art arda çalıştırıldığında ikinci çalıştırma
`changed=0` üretecek şekilde tasarlandı — bu, "gerçekten idempotent mi"
sorusuna somut bir kabul kriteri sağlıyor.
