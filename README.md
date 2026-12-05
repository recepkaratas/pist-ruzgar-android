# Pist Rüzgâr (Android)

Çorlu pist başı meteoroloji istasyonunun canlı verisini gösteren Android uygulaması.
Kayıt ve geçmiş oynatma yoktur; yalnızca canlı veri ve Çorlu meydanı TAF tahmini (internet gerekir).

**Sürüm 1.5.1** (05.12.2026)

## APK nasıl alınır
Depoya her gönderimde GitHub Actions APK'yı derler ve **Releases** bölümüne
`pist-ruzgar-vX.Y.Z.apk` adıyla koyar. Telefondan Releases sayfasını açıp APK'yı indirin.

## Sürüm güncelleme
`app/build.gradle` içinde `appVersionName` değerini artırın ve `appVersionCode` değerini
bir artırın; `app/src/main/assets/index.html` içindeki `APP_VERSION` aynı olmalı.

## Kullanım
- Telefon istasyonun ağına (Wi-Fi) bağlı olmalıdır.
- İstasyon adresi varsayılan olarak `10.1.7.8`'dir; ekranın altındaki
  "İstasyon: …, değiştir" ile değiştirilebilir.

Yardımcı bilgi ekranıdır, resmi METAR/ATIS yerine geçmez.

---
Pist Rüzgâr Android, sürüm 1.5.1 (05.12.2026)
