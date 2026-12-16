# 🌦️ DLS Weather — Home Assistant Entegrasyonu

[![Sponsor](https://img.shields.io/badge/Sponsor-Deeplab--Studio-ea4aaa?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/Deeplab-Studio)
![HACS Custom](https://img.shields.io/badge/HACS-Custom-orange.svg)
![Version](https://img.shields.io/badge/dynamic/json?url=https://raw.githubusercontent.com/Deeplab-Studio/DLS-Weather-HA/main/custom_components/dls_weather/manifest.json&query=%24.version&label=version&color=blue)
![IoT Class](https://img.shields.io/badge/IoT%20class-local__polling-green)

İngilizce doküman: **[README.md](README.md)**

**DLS Weather Node** istasyonunuzun ölçümlerini Home Assistant'a taşır. Bu özel entegrasyon,
DLS Weather Node'un yerel JSON API'sinden veri okur ve her ölçümü bir Home Assistant sensörü
olarak yayınlar — bulut hesabı, internet bağımlılığı veya API anahtarı gerekmez.

---

## ✨ Özellikler

- **Tamamen yerel** — cihazın `/api/weather` uç noktasıyla doğrudan konuşur (`local_polling`)
- **Otomatik sensörler** — node yalnızca raporladığı değerleri doldurur; olmayan donanım
  (ör. yağmur ölçer yok) `unknown` döner, sahte sıfır yazılmaz
- **Home Assistant'a uygun sensör metadatası** — device class, birim, state class ve ikonlar
  tanımlıdır; istatistik, geçmiş grafikleri, otomasyonlar ve panolar doğrudan çalışır
- **Tek adımlı kurulum** — sadece node'un IP adresini girmeniz yeterli
- **10 saniyede bir güncelleme** — taze veri, minimum trafik

---

## 📋 Gereksinimler

| Gereksinim | Detay |
| :--- | :--- |
| Home Assistant | 2023.6 veya üstü (`async_forward_entry_setups` kullanılıyor) |
| DLS Weather Node | `GET http://<node-ip>/api/weather` sunan firmware ([DLS-Weather-Node](https://github.com/Deeplab-Studio/DLS-Weather-Node)) |
| Ağ | Home Assistant ile node aynı LAN/VLAN'da birbirine erişebilmeli |
| Platform | Herhangi bir Home Assistant kurulumu (OS, Container, Supervised, Core) |

> Entegrasyonun Python paket bağımlılığı yoktur — Home Assistant ile birlikte gelen `aiohttp`
> kullanılır.

---

## 🚀 Kurulum

### Seçenek A — HACS (önerilen)

Bu entegrasyon varsayılan HACS kataloğunda **yoktur**, bu yüzden bir kez özel depo olarak
eklemeniz gerekir.

1. Home Assistant'ta **HACS**'i açın.
2. Sağ üstteki **⋮** (üç nokta) menüsü → **Custom repositories**.
3. Depo adresini girin ve kategorisini seçin:
   - **Repository:** `https://github.com/Deeplab-Studio/DLS-Weather-HA`
   - **Type:** `Integration`
4. **Add**'e tıklayın ve pencereyi kapatın.
5. HACS içinde **DLS Weather** olarak arayın ve açın.
6. **Download**'e tıklayın ve sürümü onaylayın.
7. **Home Assistant'ı yeniden başlatın** (Settings → System → Restart).

### Seçenek B — Manuel kurulum

1. Depoyu indirin veya klonlayın:
   ```bash
   git clone https://github.com/Deeplab-Studio/DLS-Weather-HA.git
   ```
2. `custom_components/dls_weather` klasörünü Home Assistant yapılandırma dizinine kopyalayın:
   ```bash
   cp -r DLS-Weather-HA/custom_components/dls_weather <config>/custom_components/
   ```
   Sonuç şöyle görünmelidir:
   ```
   <config>/custom_components/dls_weather/
   ├── __init__.py
   ├── config_flow.py
   ├── const.py
   ├── coordinator.py
   ├── manifest.json
   ├── sensor.py
   ├── strings.json
   ├── icon.svg
   └── translations/
       └── en.json
   ```
3. **Home Assistant'ı yeniden başlatın**.
4. Tarayıcıyı sert yenileyin (Ctrl/Cmd + Shift + R); entegrasyon arayüzde görünecektir.

---

## ⚙️ Yapılandırma

1. **Settings → Devices & Services** sayfasına gidin.
2. **+ Add Integration**'a tıklayıp **DLS Weather**'i arayın.
3. DLS Weather Node'un **IP adresini** girin, örneğin `192.168.1.42`.
   - Node'un LAN IP'sini kullanın (herkese açık bir adres değil).
   - `http://` veya sonda yol eklemeyin; entegrasyon `http://<ip>/api/weather` adresini
     kendisi oluşturur.
4. **Submit**'e tıklayın. Entegrasyon hemen oluşur, sensörler birkaç saniye içinde görünür.

### Eklemeden önce hızlı kontrol

Aynı ağdaki bir bilgisayardan node'un cevap verdiğini doğrulayın:

```bash
curl http://192.168.1.42/api/weather
```

Sağlıklı bir node şuna benzer JSON döndürür:

```json
{
  "status": true,
  "temperature": 21.4,
  "humidity": 54.2,
  "pressure": 1012.8,
  "air_quality": 48213,
  "uv_index": 2.1,
  "wind_speed": 3.4,
  "wind_dir": 212,
  "rain_rate": 0.0,
  "rain_daily": 1.2,
  "voltage": 4.02,
  "battery": 96,
  "last_send": 1734350400
}
```

Bu istek başarısızsa önce ağ/cihaz sorununu çözün — entegrasyon da aynı sorunu yaşar.

---

## 📊 Sensörler

Eklenen her node için aşağıdaki sensörler oluşturulur (isimler `DLS` önekiyle gelir):

| Sensör | JSON anahtarı | Birim | Device class | İkon |
| :--- | :--- | :--- | :--- | :--- |
| DLS Temperature | `temperature` | °C | `temperature` | `mdi:thermometer` |
| DLS Humidity | `humidity` | % | `humidity` | `mdi:water-percent` |
| DLS Pressure | `pressure` | hPa | `pressure` | `mdi:gauge` |
| DLS Air Quality | `air_quality` | — | — | `mdi:blur` |
| DLS UV Index | `uv_index` | — | `uv_index` | `mdi:weather-sunny` |
| DLS Wind Speed | `wind_speed` | m/s | `wind_speed` | `mdi:weather-windy` |
| DLS Wind Direction | `wind_dir` | ° | — | `mdi:compass` |
| DLS Rain Rate | `rain_rate` | mm/h | `precipitation_intensity` | `mdi:weather-rainy` |
| DLS Daily Rain | `rain_daily` | mm | `precipitation` | `mdi:cup-water` |

Notlar:

- `air_quality`, node'daki BME680 sensörünün ham gaz direncidir (yüksek değer = temiz hava);
  göreli bir göstergedir, AQI skoru değildir.
- Node'da bir sensör yoksa ilgili JSON anahtarı gelmez ve o sensör `unknown` görünür.
- Sensörler 10 saniyede bir güncellenir ve recorder/istatistiklerde normal `measurement`
  sensörü olarak kaydedilir.

---

## 🩺 Sorun Giderme

| Belirti | Muhtemel neden / çözüm |
| :--- | :--- |
| Entegrasyon **Add Integration** listesinde yok | `custom_components/dls_weather` doğrudan config dizini altında değil ya da Home Assistant yeniden başlatılmadı. Loglarda `dls_weather` arayın. |
| Sensörler sürekli **unknown** | Home Assistant node'a ulaşamıyor ya da node'da henüz ölçüm yok. `curl http://<ip>/api/weather` ile test edin. |
| Bazı sensörler **unknown** | Node'da o sensör yoksa normaldir (ör. yağmur ölçer veya UV sensörü yok). |
| IP adresi değişti (DHCP) | Entegrasyonu silip yeni IP ile yeniden ekleyin veya router'da statik DHCP rezervasyonu yapın. |
| Loglarda `DLS fetch failed` | Zaman aşımı (5 sn) veya bağlantı reddi. Wi-Fi, VLAN izolasyonu ve node web sunucusunu kontrol edin. |
| Node `{"status": false}` döndürüyor | Firmware ayakta ama henüz geçerli sensör verisi yok; bir sonraki ölçüm döngüsünü bekleyin. |
| Ham JSON'u görmek istiyorum | Tarayıcıda `http://<ip>/api/weather` adresini açın ya da Home Assistant'ta Developer Tools → States bölümünden varlık özelliklerine bakın. |

Loglar: **Settings → System → Logs**, `dls_weather` ile filtreleyin.

---

## 🔗 İlgili projeler

| Proje | Açıklama |
| :--- | :--- |
| [DLS-Weather-Node](https://github.com/Deeplab-Studio/DLS-Weather-Node) | Topluluk hava durumu istasyonları için ESP32 firmware'i (bu entegrasyonun konuştuğu cihaz) |
| [DLS-Weather-Service](https://github.com/Deeplab-Studio/DLS-Weather-Service) | Node'lardan veri toplayan bulut ingest/API servisi |
| [DLS Weather](https://wx.dlab.tr) | Herkese açık hava durumu haritası ve istasyon geçmişi |

---

## 📄 Lisans

Bu proje [Deeplab Studio](https://deeplabstudio.com) tarafından yayınlanmaktadır. Depoda şu an
lisans dosyası bulunmamaktadır; yeniden dağıtım öncesi Deeplab Studio ile iletişime geçin.

---

[Deeplab Studio](https://deeplabstudio.com) tarafından ☕ ile yapıldı — entegrasyon işinize
yarıyorsa [sponsor olmayı](https://github.com/sponsors/Deeplab-Studio) düşünebilirsiniz.
