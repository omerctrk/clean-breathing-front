<div align="center">

# Clean Breathing

**Hava kalitesi göstergeleri için etkileşimli harita arayüzü**

![React](https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-B58900?style=flat-square&logo=javascript&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white)
![Demo](https://img.shields.io/badge/Durum-Frontend%20Demo-0F766E?style=flat-square)

[Özellikler](#özellikler) · [Yerel çalıştırma](#yerel-çalıştırma) · [Proje yapısı](#proje-yapısı) · [Mevcut kapsam](#mevcut-kapsam)

</div>

---

Türkiye'deki şehirler ve haritadan seçilen konumlar üzerinden hava kalitesi göstergelerini sunan React arayüzü.

> **Veri durumu:** AQI, kirletici değerleri, sıcaklık, nem ve bölgesel göstergeler mevcut sürümde `src/utils/aqi.js` içinde rastgele üretilir. Bunlar canlı ölçüm verileri değildir.

## Özellikler

| Alan | Arayüz davranışı |
| :--- | :--- |
| **Konum seçimi** | Şehir listesinden seçim, haritaya tıklama veya işaretçiyi sürükleme |
| **Harita** | Leaflet üzerinde OpenStreetMap harita katmanı |
| **Hava kalitesi** | AQI değeri, renkli durum göstergeleri ve seviye açıklamaları |
| **Kirleticiler** | PM2.5, PM10, NO₂, SO₂ ve CO göstergeleri |
| **Ek bilgiler** | Sıcaklık, nem, nüfus, yoğunluk ve yakınlık için demo değerler |
| **Giriş arayüzü** | Harici bir backend'in Google giriş adresine yönlendirme |

## Teknolojiler

**React 19 · JavaScript · CSS · Leaflet 1.9.4 · OpenStreetMap · Font Awesome**

Proje Create React App / `react-scripts` tabanlıdır. Leaflet dosyaları CDN üzerinden yüklenir; harita katmanları için internet bağlantısı gerekir.

## Yerel çalıştırma

Node.js ve npm kurulu bir ortamda:

```bash
git clone https://github.com/omerctrk/clean-breathing-front.git
cd clean-breathing-front
npm ci
npm start
```

Arayüz: [http://localhost:3000](http://localhost:3000)

| Komut | Açıklama |
| :--- | :--- |
| `npm start` | Geliştirme sunucusunu başlatır |
| `npm test` | Test çalıştırıcısını etkileşimli izleme modunda açar |
| `npm run build` | Yayına hazırlanan çıktıyı `build/` klasörüne üretir |

## Proje yapısı

| Yol | İçerik |
| :--- | :--- |
| `src/App.js` | Ana uygulama bileşimi |
| `src/components/` | Başlık, harita, AQI bilgisi, seviye açıklamaları ve alt bilgi |
| `src/hooks/useMap.js` | Harita kurulumu ve konum etkileşimleri |
| `src/hooks/useGoogleAuth.js` | Google giriş yönlendirmesi |
| `src/constants/` | Şehirler ve AQI seviye tanımları |
| `src/utils/aqi.js` | Rastgele demo verilerinin üretilmesi ve göstergelerin güncellenmesi |
| `src/styles/` | Arayüz stilleri |
| `public/` | Statik dosyalar |

## Mevcut kapsam

Bu depo yalnızca frontend'i içerir. Canlı hava kalitesi servisinden veri alma mevcut uygulamanın parçası değildir. Google giriş düğmesi ayrı bir backend adresine yönlenir; kimlik doğrulamanın çalışması o servisin kullanılabilirliğine bağlıdır.

Gerçek veri entegrasyonu ve backend kurulumu, bu frontend'in yerel olarak görüntülenmesinden ayrı işlerdir.
