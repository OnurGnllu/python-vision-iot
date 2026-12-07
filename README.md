# Python Vision & IoT

Python ile görüntü işleme ve IoT çalışmalarım: MediaPipe ile el takibi, OpenCV ile yüz tanıma, MQTT ile cihaz haberleşmesi, PyQt5 masaüstü arayüzleri, MySQL ve web'den veri çekme.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square)
![PyQt5](https://img.shields.io/badge/PyQt5-41CD52?style=flat-square&logo=qt&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-paho-660066?style=flat-square&logo=mqtt&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

## Projeler

| Klasör | İçerik |
|---|---|
| [`hand-tracking`](hand-tracking) | MediaPipe ile el takibi modülü ve üzerine kurulu etkileşimli uygulamalar |
| [`face-recognition/haar-cascade-demo`](face-recognition/haar-cascade-demo) | OpenCV Haar Cascade ile kameradan yüz algılama |
| [`face-recognition/face-attendance`](face-recognition/face-attendance) | Yüz tanımalı yoklama: tanınan kişiyi saatiyle kaydeder, MQTT ile bildirir |
| [`desktop-gui`](desktop-gui) | PyQt5 arayüzleri: döviz çevirici ve MySQL'e kaydeden çoklu kur uygulaması |
| [`mysql-basics`](mysql-basics) | `mysql.connector` ile bağlantı ve temel sorgular |
| [`web-scraping`](web-scraping) | `requests`, BeautifulSoup ve XML ile web'den veri çekme (döviz kurları) |

## El takibi

`ElizlemeModulu_v3.py` içindeki `handDetector` sınıfı, MediaPipe Hands'i yeniden kullanılabilir hale getiriyor: eli bulma, 21 eklem noktasının konumu, el çerçevesi, hangi parmakların açık olduğu ve iki parmak arası mesafe. Uygulamalar bu sınıfı kullanıyor:

| Dosya | Ne yapıyor |
|---|---|
| `SanalFare.py` | İşaret parmağıyla imleci hareket ettirme, iki parmakla tıklama |
| `SanalHesapMakinesi.py` | Havadaki tuşlara dokunarak hesap yapma |
| `SesDuzeyiniElleKontrolEtme-1.py` | Başparmak ile işaret parmağı arasındaki mesafeyle sistem sesini ayarlama |
| `SanalBoyama-1.py` | Parmakla ekrana çizim, üst menüden renk seçimi |
| `ParmakSayma-1.py` | Açık parmak sayısını tanıma |
| `YilanOyunu.py`, `pong oyunu`, `BasitOyun.py` | El hareketiyle oynanan oyunlar |

## Yüz tanımalı yoklama

```
Kamera ──► face_recognition ──► tanınan kişi ──► yoklama dosyası (ad, saat)
                                            └──► MQTT bildirimi
```

`images/` klasöründeki her fotoğraf bir kişi olarak öğrenilir; dosya adı kişinin adı olur. Bilinmeyen yüzler "Unknown" olarak işaretlenir.

## Kurulum

```bash
pip install opencv-python mediapipe numpy paho-mqtt pyqt5 requests beautifulsoup4 mysql-connector-python
pip install face_recognition   # yüz tanıma için (dlib gerektirir)
```

MQTT bilgileri koda yazılmaz, ortam değişkeninden okunur:

```bash
# Windows
set ADAFRUIT_USERNAME=kullanici_adi
set ADAFRUIT_KEY=anahtar
```

Kamera kullanan betikler varsayılan kamerayla (`VideoCapture(0)`) çalışır.

## Not

Bu çalışmalar 2022–2023'te görüntü işleme ve IoT entegrasyonunu öğrenirken yazıldı. Yüz tanıma projesini denerken `images/` klasörüne yalnızca izni alınmış kişilerin fotoğraflarını koyun.
