# ecommerce-sales-strategy

[English](README.md)

Yapay zekâ asistanınızı bir mağazanın satışı üzerinde stratejist gibi çalıştıran bir skill. Önce sitede ne olduğuna bakar, her fikri bir ilkeye ve kanıtına bağlar, kampanyanın para kazandırıp kazandırmadığını hesaplar ve hukuken riskli olanı ayıklar. Her sektörden e-ticaret ve hizmet sitesi için.

## Ne yapar

- **Kampanyaları denetler:** hangi indirimler çakışıyor, ne eksik, en kötü senaryo sepeti size kaça mal oluyor
- **Gerekçeli fikir önerir:** her fikrin yanında dayandığı ilke, gereken efor ve kararı kimin vereceği yazar
- **Ekonomiyi kontrol eder:** katkı payı, başa baş ROAS, kupon yığılması, puan borcu
- **Huniyi planlar:** kanallar, otomatik akışlar, izlenecek olaylar, başlangıç bütçe payı
- **Yeni site kurdurur:** kapsam soruları, sayfa sayfa içerik, SEO, hız, hukuk sayfaları, yayın kontrol listesi
- **Hayır der:** işinize uymayan fikirleri nedeniyle birlikte yazar

## Kurulum

**Claude Code**, eklenti olarak (Türkçe sürüm):

```
/plugin marketplace add ahmetutkukoc-sys/ecommerce-sales-strategy
/plugin install ecommerce-sales-strategy-tr@ecommerce-sales-strategy
```

İngilizce sürümün adı `ecommerce-sales-strategy`. İkisi aynı işi yapar; yalnız birini kurun.

**Claude Code**, elle: `tr/skills/ecommerce-sales-strategy-tr` klasörünü `~/.claude/skills/` içine kopyalayın.

[Agent Skills](https://agentskills.io) biçimini destekleyen **diğer asistanlar:** aynı klasörü o asistanın skill klasörüne kopyalayın.

## Kullanım

> Sitemize bak, hangi kampanya fazla, hangisi eksik söyle.

> Kahve mağazamız için abonelik teklifi tasarla ve kâr bıraktığını kontrol et.

> Sıfırdan mobilya mağazası kuruyoruz. Hangi sayfada ne olmalı?

## İçinde ne var

| Dosya | İçerik |
|---|---|
| [`SKILL.md`](tr/skills/ecommerce-sales-strategy-tr/SKILL.md) | Çalışma sırası, iş türleri, ilke tablosu, kampanya ekonomisi, huni ve ölçüm, Türkiye hukuk ve etik filtresi |
| [`kaynaklar.md`](tr/skills/ecommerce-sales-strategy-tr/references/kaynaklar.md) | Kitaplar, makaleler, vaka rakamları ve bağlantılar |
| [`fikir-kutuphanesi.md`](tr/skills/ecommerce-sales-strategy-tr/references/fikir-kutuphanesi.md) | Sektörden bağımsız fikirler, önerilmeyenler, dönüşümlü mekanikler, kampanya takvimi |
| [`site-kurulumu.md`](tr/skills/ecommerce-sales-strategy-tr/references/site-kurulumu.md) | Kapsam soruları, sayfa içerikleri, SEO, hız, ölçüm, yayın kontrol listesi |

## Sınırları

- Hukuk notları ve kampanya takvimi Türkiye içindir. Genel hatırlatmadır, hukuki görüş değildir; kampanya ve sözleşme metinlerini bir hukukçuya kontrol ettirin.
- Vaka rakamları Aralık 2026'da derlendi. Birine sunmadan önce güncelliğini kontrol edin.

## Katkı

Hata bildirimi ve pull request'lere açıktır; en çok da başka ülkelerin hukuk notları ve kampanya takvimleri ile rakam düzeltmeleri işe yarar. Her rakama kaynak bağlantısı ekleyin; müşteri adı ve özel bilgi yazmayın.

## Lisans

[MIT](LICENSE)
