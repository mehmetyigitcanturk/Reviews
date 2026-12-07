# Gittim. Tattım. Yazdım.

Gittiğim yerler, yediğim ve içtiğim şeyler hakkında kişisel, eleştirmen tarzı bir yorum defteri.
Herkes okuyabilir, içeriği yalnızca repo sahibi ekler (değişiklik = commit).

Statik bir site: derleme yok, bağımlılık yok. Tek dosya (`index.html`), veri JSON'da, fotoğraflar klasörde.

## Yapı

```
index.html          sayfa (HTML + CSS + JS)
favicon.svg         site logosu (imza): açık temada koyu zeminli, koyu temada açık zeminli (otomatik)
icon-dark.svg, icon-light.svg, *.png   sabit logo dosyaları (koyu ve açık zeminli; ana ekran simgesi için)
data/entries.json   yorumlar
data/wishes.json    sıradaki duraklar
photos/             yorum fotoğrafları
```

## Yayınlamak (GitHub Pages)

1. Repoyu GitHub'da oluştur ve bu klasörü push et.
2. **Settings → Pages → Build and deployment**: Source `Deploy from a branch`, Branch `main`, klasör `/ (root)`.
3. Birkaç dakika sonra site `https://<kullanıcı>.github.io/<repo>/` adresinde açılır.

Yerelde denemek için: `python3 -m http.server` ve `http://localhost:8000` (dosyayı çift tıklayıp açarsan tarayıcı `fetch`'i engeller).

## Yorum eklemek

`data/entries.json` içine yeni bir nesne ekle, fotoğrafları `photos/` altına koy:

```json
{
  "id": "mekan-adi",
  "kind": "food",
  "title": "Mekanın adı",
  "place": "Semt / adres",
  "city": "Şehir",
  "date": "2026-06-18",
  "rating": 4,
  "fav": false,
  "created": 1796606400000,
  "url": "https://maps.app.goo.gl/...",
  "note": "Yorum. Boş satırla paragraf ayrılır; ilk paragraf giriş olur.",
  "history": "İsteğe bağlı tarihçe bölümü.",
  "photos": ["photos/mekan-adi-01.jpg"]
}
```

- `kind`: `place` (mekân), `food` (yemek), `drink` (içecek) veya `sight` (görülecek yer)
- `rating`: 1–5
- `date`: `YYYY-MM-DD`; `created`: sıralama için milisaniye cinsinden zaman damgası
- `url`, `history`, `fav` isteğe bağlı

Sıradaki duraklar `data/wishes.json` içinde (`text`, `url`, `done`).

## Gizlilik

Repo herkese açıksa fotoğraflar da herkese açıktır. Yüzü seçilen kişi ve çocuk içeren kareleri koyma, konum bilgisi (EXIF) taşıyan orijinalleri yükleme.
