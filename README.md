# Gonderi Kutuphanesi Android

Bu proje, `gonderi-kutuphanesi_5.html` dosyasinin Android APK halidir.

## Ozellikler

- `archive.json` uygulamaya gomulu ilk veri olarak gelir.
- Panelden `JSON Ekle` ile secilen dosya uygulama icinde kalici saklanir.
- `JSON Kaldir` eklenen dosyayi siler ve gomulu ilk arsive doner.
- Kart ve klasor degisiklikleri mobil uygulamada otomatik kaydedilir.
- GitHub Actions, her `main` guncellemesinde APK artifact'i uretir.

## APK

GitHub'da `Actions` sekmesine girip son `Build APK` calismasini acin. `Artifacts` bolumundeki `gonderi-kutuphanesi-apk` dosyasini telefondan indirebilirsiniz.

## Guncelleme: Arama sirlama + arayuz

- Arama artik her kart icin bir "alaka yuzdesi" hesapliyor (`matchQuality`, `index.html`
  icinde). Sonuclar bu puana gore **en alakali / birebir ayni** sonuctan **en alakasiza**
  dogru siralaniyor; esit puanlarda en yeni kayit once gelir.
- Her arama sonucu kartinin ust kisminda "Tam eslesme" veya "%N uyum" rozeti gosteriliyor,
  boylece siralamanin neye gore yapildigi gorunur hale geldi.
- Uygulamadaki tum unicode/emoji simgeler (☰ ⌂ ‹ × ✎ ✕ ↗ vb.) ince cizgili, tutarli SVG
  ikonlarla degistirildi; arama kutusuna buyutec ikonu ve temizle (x) butonu eklendi.
- Uygulama launcher ikonu (`app/src/main/res/drawable/ic_launcher.xml`), eski kaba
  dikdortgen cizimden, uygulamanin koyu/altin temasiyla uyumlu bir "arsiv karti + buyutec"
  motifine yenilendi.
