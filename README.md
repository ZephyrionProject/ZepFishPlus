# ZepFishPlus

![Minecraft](https://img.shields.io/badge/Minecraft-1.21%2B-2ea043?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Paper%20%2F%20Purpur-3b82f6?style=flat-square)
![Java](https://img.shields.io/badge/Java-21%2B-f59e0b?style=flat-square)
![Lisans](https://img.shields.io/badge/Lisans-T%C3%BCm%20Haklar%C4%B1%20Sakl%C4%B1d%C4%B1r-64748b?style=flat-square)

EvenMoreFish ile entegre çalışan girdap (hotspot) balıkçılık etkinliği eklentisi. Belirli saatlerde veya yönetici komutuyla su yüzeyinde özel balıkçılık noktaları açar ve oyunculara anlık etkinlik takibi sunar.

> Bu depo yalnızca tanıtım ve bilgilendirme amaçlıdır. Eklentinin kaynak kodları ve derlenmiş `.jar` dosyası bu depoda yer almaz.

## Özellikler

- **Girdap (Hotspot) Etkinlikleri:** Farklı türlerde ve sürelerde aktif olan balıkçılık bölgeleri ile sunucuda hareketli etkinlik döngüsü.
- **EvenMoreFish Entegrasyonu:** EvenMoreFish balık havuzu ve etkinlik mekanikleriyle doğrudan uyumlu çalışma.
- **Katılım Şartları:** Hotspot türlerine göre özelleştirilebilir katılım ve avlanma gereksinimleri.
- **Anlık Süre ve Durum Takibi:** Oyuncuların `/balik` komutuyla aktif etkinlikleri ve kalan süreyi kolayca görüntüleyebilmesi.

## Gereksinimler ve Uyumluluk

| Bileşen | Durum |
| :--- | :--- |
| Paper / Purpur 1.21+ | Zorunlu |
| Java 21+ | Zorunlu |
| EvenMoreFish | Opsiyonel (özel balık havuzu entegrasyonu) |

## Komutlar

| Komut | Kısaltmalar | Açıklama | Yetki |
| :--- | :--- | :--- | :--- |
| `/balik` | `/balık`, `/etkinlik`, `/girdap`, `/fish` | Aktif balık etkinliklerini ve kalan süreyi gösterir | `zepfishplus.use` |
| `/zepfish [admin]` | `/zfish` | Yönetici etkinlik kontrol komutları | `zepfishplus.admin` |

## Yetkiler

| Yetki | Açıklama | Varsayılan |
| :--- | :--- | :--- |
| `zepfishplus.use` | Etkinlik durumunu görüntüleme | Herkes |
| `zepfishplus.admin` | Etkinlik başlatma, durdurma ve yönetim | OP |

## Satın Alma ve Destek

- **Web Sitesi:** [zephyrionproject.com](https://zephyrionproject.com)
- **GitHub:** [github.com/ZephyrionProject](https://github.com/ZephyrionProject)

---

© Zephyrion Project. Tüm hakları saklıdır. İzinsiz kopyalanamaz, dağıtılamaz veya yeniden paylaşılamaz.
