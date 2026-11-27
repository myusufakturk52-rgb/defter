# Büşra'nın Defteri 🐾

Telefona uygulama gibi kurulabilen bir web uygulaması (PWA). App Store / Play Store gerekmez, internetsiz de çalışır.

## İçinde neler var

- **🌸 Bugün:** günlük plan (saatli/saatsiz işler), haftalık şerit, ruh hali, sticker yapıştırılan “günün sayfası”, günlük not, dünden kalan işleri taşıma
- **📖 Okuma:** kronometre (uygulama kapansa da saymaya devam eder), kitap listesi (Okuyorum / Okuyacağım / Bitirdim), puan, alıntı notu, son 7 gün grafiği, günlük seri, yıllık kitap hedefi
- **🎯 Hedefler:** uzun vadeli hedefler, adımlar, hedef tarihi, “neden istiyorum” notu
- **🐾 Albüm:** 48 sticker; iş bitirince, kitap okuyunca, kitap/hedef bitirince kazanılır
- **⚙️ Ayarlar:** isim, yıllık kitap hedefi, yedek alma / yükleme

## Kişiselleştirme

`index.html` dosyasının en üstündeki `HEDIYE_NOTU` ve `HEDIYE_IMZA` satırlarını değiştir; ilk açılışta Büşra bu notu görür.

## Bilgisayarda denemek

```powershell
python -m http.server 5179
```

Sonra tarayıcıda `http://localhost:5179` aç.

## Telefona kurmak

Uygulamanın internette bir adreste durması gerekiyor (örn. GitHub Pages — ücretsiz). Adres hazır olunca:

- **iPhone:** Safari’de adresi aç → Paylaş → **Ana Ekrana Ekle**
- **Android:** Chrome’da aç → ⋮ menü → **Ana ekrana ekle / Uygulamayı yükle**

> Bilgiler sadece Büşra’nın telefonunda saklanır, hiçbir sunucuya gitmez. Ayarlar’dan arada bir **Yedek al** demek iyi olur.

## Güncelleme yaparsan

Dosyaları değiştirip tekrar yükle, `sw.js` içindeki `CACHE = 'defter-v1'` sürümünü bir artır (`v2`). Telefondaki bilgiler silinmez.
