# Otonom İHA görev yazılımı

*[English](README.en.md)*

ArduPilot tabanlı dört motorlu dron için ROS 2 görev yazılımı: verilen koordinata engellerden kaçarak gider, kamerada seçilen nesneyi takip eder, rüzgâr / batarya / GPS sorunlarında kendi kararıyla eve döner.

> **Durum:** Bütün sonuçlar **simülasyondan** (Gazebo 11 + ArduPilot SITL). Gerçek dronda henüz uçurulmadı; sıradaki aşama bu.

https://github.com/user-attachments/assets/62bc1601-c6bb-46cd-b127-f53e8e48ab0b

[Videoyu 1080p indir](docs/tanitim.mp4)

> **Kaynak kod:** Bu depo yalnızca tanıtım içindir, kod içermez. İş başvurusu veya teknik inceleme için kodu görmek isterseniz GitHub profilimden bana ulaşabilirsiniz.

## Neler yapıyor

| | |
|---|---|
| **Hedef verme** | Google Maps'ten kopyalanan koordinat veya link, derece-dakika-saniye, Mission Planner rotası, haritada *Fly To Here*. Kalkmadan önce özet gösterip onay ister. |
| **Engelden kaçınma** | 360° lidar ve derinlik kamerası tek taramada birleşir. Hız, engelin önünde durabilecek kadar sınırlanır. |
| **Nesne takibi** | YOLO11n + ByteTrack ile seçilen kişi/araç ya da renk/ArUco. Takip hızı nesnenin tahmini hızına göre ayarlanır. |
| **Rüzgâr** | Konum tutmak için gereken gövde eğiminden rüzgâr yükü hesaplanır; sınıra yaklaşınca yavaşlar, eve döner ya da iner. |
| **GPS kaybı** | EKF optik akış + mesafe sensörüne geçer, geldiği yoldan döner. |
| **Manuel devir** | RC kumanda her zaman önceliklidir. Otonoma dönünce "nereye gidelim?" diye sorar. |
| **Kayıt** | Video, konum etiketli fotoğraf, HTML rapor, Google Earth izi (KML), CSV. |

## Sıradaki aşama: gövde

![Gövde tasarımı](docs/govde.png)

Yazılım simülasyonda çalışıyor, sıradaki hedef onu kendi gövdesinde uçurmak. Gövde dört pervaneyle havada duruyor; kanat ve V kuyruk biçimin parçası, taşımaya katkısı yok.

![Ölçüler](docs/govde-olculer.png)

| | |
|---|---|
| **Kanat açıklığı** | 1 m, dış kanatlar sökülebiliyor |
| **Gövde** | 25 parça 3B baskı (PETG), içinde karbon borular |
| **İtki** | 4 × 3508 700KV motor, 12 inç pervane |
| **Uçuş kontrolcüsü** | Pixhawk 6C, ArduCopter |
| **Hesaplanan ağırlık** | yaklaşık 2,8 kg |

![Parçalar](docs/govde-parcalar.png)

> Görseller 3B modeldendir, ölçüler mm. Gövde henüz üretilmedi; ağırlık hesapla bulundu, tartılmadı.

**Yol haritası:** motor yuvası ve ayak için deneme baskısı → motor bağlantısı ve kablo geçişlerinin güçlendirilmesi → pervanesiz masaüstü testi → dış kanatlar takılmadan ilk uçuş.

## Sistem mimarisi

![Sistem mimarisi](docs/mimari.png)

Görev yazılımı yardımcı bilgisayarda çalışır ve ArduCopter'a yalnızca hız/konum hedefi verir. Dengeleme, failsafe ve geofence uçuş kontrolcüsünde kalır; bu yüzden yazılım çökse de dron kendi başına eve dönebilir (bu durum `kill -9` ile test edildi).

```mermaid
stateDiagram-v2
    direction LR
    [*] --> ÖnKontrol
    ÖnKontrol --> Kalkış: onay + arm
    Kalkış --> Git: rüzgâr uygun
    Git --> Bekle: varıldı
    Bekle --> Git: yeni hedef
    Bekle --> Takip: nesne seçildi
    Takip --> Bekle: bırak
    Git --> Devralındı: RC modu değişti
    Devralındı --> Bekle: GUIDED'a dönüş
    Git --> Eve: batarya / rüzgâr / GPS
    Bekle --> Eve
    Takip --> Eve
    Eve --> İniş
    İniş --> [*]
```

## Test sonuçları

Birim testleri: **46/46**. Uçuş senaryoları (geçen / toplam kontrol):

| Senaryo | Sonuç | Ölçülen |
|---|---|---|
| Duvarın arkasındaki hedef, düşük bataryada dönüş | 12/13 | duvara en yakın 3,5 m; kalkış noktasının 3,0 m yanına indi (o sürümde sınır 3 m) |
| Kırmızı nesneyi ara, bul, takip et | 14/14 | konum hatası 0,9 m |
| YOLO ile kişi seçme ve takip, RC devri | 18/18 | yürüyen kişiyi 7,6 m'den izledi |
| Lidarın göremediği alçak engel | 6/6 | derinlik kamerasıyla aştı |
| Failsafe ayarları, script çökmesi (`kill -9`) | 10/10 | uçuş kontrolcüsü kendi başına RTL yaptı |
| Koordinat biçimleri, onay, manuelden sonra soru | 24/24 | 0,1–0,4 m varış hatası |
| 5 m/s giden araç | 11/11 | 49 m boyunca izledi |
| 8 m/s rüzgâr, %30 ani rüzgâr | 12/12 | rüzgârı 7,6 m/s ölçtü, 0,8 m hatayla vardı |
| 14 m/s rüzgâr, %30 ani rüzgâr | 10/12 | **hedefe varmadı**: sınıra yaklaşınca eve dönüp 2 m hatayla indi |
| 24 m/s rüzgâr | 4/6 | göreve çıkmadı, 6,6 m sürüklenip indi; hangi kuralın indirdiği loglardan doğrulanamadı |
| Mission Planner rotası ve *Fly To Here* | 17/17 | 226 m uçuşta 0,2 m hata |
| GPS kesilmesi | 8/8 | GPS'siz dönüp 1,7 m hatayla indi |
| 6 m yükselen arazi | 6/6 | yerden en az 4,5 m (hedef 5 m) |
| Alandaki üç nesneyi bul ve ziyaret et | 9/9 | üçü de bulundu, çift kayıt yok |
| Uçarken hedef değiştirme, rotaya nokta ekleme | 11/11 | 3 denemede 3, varılan noktalar atlandı |

Senaryolar geliştirme boyunca (24 Kasım – 23 Aralık 2026) farklı sürümlerde koşuldu; hepsi son sürümle baştan tekrarlanmadı.

Senaryolar yazılımı gerçekten çalıştırır, terminal komutlarını yollar ve sonucu dronun kendi kestirimiyle değil **Gazebo'daki gerçek konumuyla** karşılaştırır.

## Zorlandığım yerler

- **Saat sıçraması.** WSL'de sistem saati ~32 saniyede bir 3 saniye atlıyordu; yazılım lidar verisini bayat sanıp dronu durduruyordu. Bütün süreler `time.monotonic()`'e taşındı.
- **Takipte konum hatası 8,7 m → ~1 m.** Dron hızlanırken öne eğiliyor, kamera ışını yanlış yere düşüyordu. Işın gerçek yönelimle döndürüldü; ölçümler aykırı değer reddi yapan alfa-beta süzgecinden geçiyor.
- **Lidar kendi gövdesini görüyordu.** Yakın yansımalar arka yarıyı kapalı gösteriyordu. Kalkıştan önce yerde otomatik öğrenilen bir maske eklendi.
- **Rüzgârda disarm olmama.** Dron yere iniyor ama uçuş kontrolcüsü inişi algılamıyordu. İrtifa, dikey hız ve mesafe sensörü aynı anda "yerde" derse devreye giren bir önlem eklendi.
- **GPS'siz dönüşte dron sandığından üç kat hızlıydı.** Kestirim düzgün görünürken gerçek konum evin 65 m ötesine taşıyordu. Oranın sabit olması ölçek hatasını gösterdi: SITL optik akışı Mission Planner'dan gelen gerçek arazi yüksekliğine göre üretiyordu, Gazebo zemini ise düzdü. Hata görev yazılımında değil, test ortamındaydı.

## Sınırlar ve sıradaki adımlar

- Gerçek dronda uçuş yapılmadı. Aerodinamik, titreşim, sensör gürültüsü ve gecikme simülasyondakinden farklı olacak.
- Tek kamerayla konum, nesnenin yerde ve zeminin düz olduğu varsayımıyla hesaplanıyor.
- YOLO11n kısa menzilde güvenilir (640 piksel girişte bir insan için ~9–12 m).
- Sırada: pervanesiz masaüstü testi → RC failsafe denemesi → açık alanda 3–5 m'de ilk uçuş → Raspberry Pi 5 üzerinde performans ölçümü.

## Haklar ve teşekkür

© 2026 Ömer Faruk Karaer. Bu depodaki metin, görsel ve videonun hakları saklıdır; izinsiz kopyalanamaz veya yeniden yayımlanamaz.

Projede kullanılan açık kaynak yazılımlar kendi lisanslarına tabidir: [ArduPilot](https://github.com/ArduPilot/ardupilot), [ardupilot_gazebo](https://github.com/khancyr/ardupilot_gazebo) (iris modeli), [Ultralytics YOLO](https://github.com/ultralytics/ultralytics), ROS 2, MAVROS, Gazebo.
