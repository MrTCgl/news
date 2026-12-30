# news

MrTCgl projelerinin ortak duyuru dosyalari ve gizlilik politikalari.
Public announcement files and privacy policies for MrTCgl apps.

- `<proje>.json`: o projenin duyurusu (bos `id` = duyuru yok)
- `privacy/<app>.md`: gizlilik politikasi

## Duyuru dosyalari

| Dosya | Proje | Nasil gorunur |
|---|---|---|
| `emlakederi.json` | Emlak Ederi (web) | Ustte bant, kullanici kapatana kadar durur |
| `eonpedia.json` | EONpedia (web + Android TWA) | Ustte bant, kullanici kapatana kadar durur |
| `durakbul.json` | DurakBul | Web'de ustte bant, Android uygulamasinda acilista popup |
| `nabkap.json` | NabKap | Acilista popup |
| `lingoball.json` | LingoBall | Acilista popup |
| `3cushionclub.json` | 3 Cushion Club | Acilista popup |
| `pofu.json` | Pofu (Android) | 0.28 ve oncesinde balonda; `surum` = Play'deki surum kodu, 0.26+ okur. 0.29+ duyurusu sunucudan gelir |

Uygulamalar dosyayi su adresten okur:
`https://raw.githubusercontent.com/MrTCgl/news/main/<proje>.json`
Degisiklik birkac dakika icinde (GitHub onbellegi ~5 dk) herkese ulasir; uygulama guncellemesi gerekmez.

## Bicim (her dosyada ayni)

```json
{
  "id": "2026-12-yeni-paket",
  "title": { "tr": "Yeni kelime paketi", "en": "New word pack" },
  "text": { "tr": "500 yeni kelime eklendi.", "en": "500 new words added." },
  "url": "https://ornek.com",
  "linkText": { "tr": "Ayrintilar", "en": "Details" },
  "start": "2026-12-01",
  "end": "2026-12-31"
}
```

- `id`: her yeni duyuruda DEGISMELI. Kullanici bir `id`'yi kapatinca o duyuruyu bir daha gormez. Bos `id` = duyuru yok.
- `title`: istege bagli (bantta kisa etiket, popup'ta baslik).
- `text`: zorunlu. `\n` yeni satir; `**kalin**` vurgu renginde; `[yazi](https://...)` baglanti (`[**Isim**](url)` = renkli, tiklanabilir isim). Bu bicimlemeyi simdilik yalniz EONpedia bandi isler. Dil kodu bulunmazsa `en`, o da yoksa duyuru gosterilmez. Uygulama baska dilleri de (`de`, `fr`...) okuyabilir. **EONpedia 11 dilde calisir** (`tr en de fr es pt it ja ko ar hi`): bandi secili arayuz dilinde gosterir, o dil yoksa `en`. Bu yuzden `eonpedia.json`'da `title` ve `text` (ve varsa `linkText`/`links[].label`) 11 dilin hepsiyle yazilir.
- `url`, `linkText`: istege bagli; yalniz `https://` baglanti.
- `links`: istege bagli, birden cok baglanti: `[{"label": {"tr": "...", "en": "..."}, "url": "https://..."}]`. Simdilik yalniz EONpedia bandi okur; digerleri yalniz `url`'yi gosterir.
- `start`, `end`: istege bagli, `YYYY-AA-GG` (Turkiye saati). Bos = hemen / suresiz.
- Duyuruyu kaldirmak: `id`'yi bosalt (`""`).

## Akis

Murat, proje envanteri projesinde Claude'a "X icin duyuru: ..." yazar.
Claude TR/EN metni hazirlar (EONpedia icin diger 9 dilin cevirisini de ekler), onay alinca ilgili dosyayi `main`'e isler ve
Uygulama Envanteri tablosunda o projenin "Duyuru sistemi" hucresine son duyuruyu yazar.

## Sablonlar

`sablonlar/` altinda tekrar kullanilabilir duyuru metinleri durur. Yeniden yayinlamak icin
sablonu ilgili `<proje>.json`'a kopyala ve `id`'yi degistir (ayni id bir daha gosterilmez).

| Sablon | Ne | Ilk kullanim |
|---|---|---|
| `kardes-projeler.json` | LingoBall + PendulArt + Tonvas tanitimi (TR/EN, 3 satir: "aciklama: Ad", ad renkli ve tiklanir) | EONpedia, 1 Ara 2026 |
| `kardes-projeler-durakbul.json` | Ayni tanitim + DurakBul + EONpedia + Temel Rasyo Analist (6 satir) | Emlak Ederi, 1 Ara 2026 |
