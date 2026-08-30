# Üsküp Öğrenci

Kuzey Makedonya'da (Üsküp) okuyan öğrenciler için tasarlanmış **mobil uygulama prototipi**. Tek bir `index.html` dosyası — derleme adımı, paket kurulumu veya sunucu yok.

**Canlı demo:** https://fwpxpxzxkg-jpg.github.io/uskup-ogrenci/

## Ne yapıyor?

| Bölüm | İçerik |
|---|---|
| **Ana sayfa** | Öğrenci kartı, **acil durum bloğu**, yeni öğrenci checklist ilerlemesi, **önemli tarihler geri sayımı** + resmî tatil takvimi, bölüm kısayolları, **öğrenci deneyimi videoları**, öğrenci haritası önizlemesi |
| **Başla** | **Yeni öğrenci checklist'i** (kayıt, ev, SIM, banka, ikamet, sigorta, ulaşım kartı, öğrenci kartı, Makedonca/İngilizce kalıplar) + **evrak merkezi**: üniversite kaydı, ikamet kartı (ilk başvuru + uzatma), beyaz karton, sağlık sigortası, noter çevirisi, vergi numarası — işaretlenebilir evrak listeleri, ilerleme çubukları, adım adım sıra |
| **Harita** | **Öğrenci Üsküp'ü**: 12 kategori — üniversiteler, yurtlar, hastaneler, eczaneler, marketler, öğrenci kafeleri, uygun restoranlar, otobüs durakları, bankalar, GSM mağazaları, havalimanı ve Türk kurumları (büyükelçilik, Eğitim Müşavirliği, YEE, TİKA) |
| **Okul** | 4 üniversite → bölümler → dersler → ders notu / sınav arşivi (üç kademeli akordeon, PDF filtresi, indirildi işareti) |
| **Konut** | Mahalleye göre filtrelenen kiralık ilanlar, harita üzerinde konum, oda/m²/kat/depozito detayları |
| **Yemek** | Türk mekânları, arama + kategori filtresi, menü, sepet, minimum tutar kontrolü, sipariş fişi ve kurye haritası |
| **Acil durum** | Her ekranda erişilebilen kırmızı blok: 112 / 194 / 192 / 193, 24 saat hastane, büyükelçilik–konsolosluk, T.C. Konsolosluk Çağrı Merkezi, danışman acil hattı, aileye konum gönderme |
| **Danışmana sor** | Her sayfada sabit WhatsApp butonu; bulunulan ekrana göre değişen hazır sorular (ör. bölüm sayfasında denklik sorusu) |
| **Bildirimler** | Alt sayfa (bottom sheet), günlük özet anahtarı |

## Teknik notlar

- **Bağımlılık yok.** Vanilla JS, framework kullanılmadı; sadece Google Fonts dışarıdan yükleniyor.
- **Tek durum nesnesi + tek `render()`.** Tüm ekranlar `S` durumundan türetiliyor, olaylar `document` üzerinde tek bir `click` dinleyicisiyle `data-act` üzerinden yönlendiriliyor (event delegation).
- **Haritalar elle yazılmış SVG.** Harita kütüphanesi yok; mahalleler ve pinler koordinatlardan çiziliyor.
- **İkonlar inline SVG path olarak** tek bir sözlükte tutuluyor, ikon dosyası isteği yapılmıyor.
- **Erişilebilirlik:** `aria-expanded`, `role="checkbox"` / `aria-checked`, `role="switch"`, ikon butonlarında `aria-label`, `prefers-reduced-motion` desteği.
- **Mobil öncelikli:** `100dvh`, `env(safe-area-inset-*)` ile çentik/gesture bar güvenliği; 760px üstünde telefon çerçevesi olarak gösteriliyor.
- **XSS'e karşı** tüm veri metinleri `esc()` ile kaçırılıyor.
- **Geri sayımlar canlı hesaplanıyor:** tarihler sabit değil, `Date` üzerinden gün farkı çıkarılıyor; 7 günden az kalan tarihler kırmızıya dönüyor.

## Veri notu

Numaralar ve kurum bilgileri prototip verisidir. **112 (tek acil), 192 (polis), 193 (itfaiye), 194 (ambulans)** Kuzey Makedonya'nın resmî acil hatlarıdır; **+90 312 292 29 29** T.C. Dışişleri Bakanlığı Konsolosluk Çağrı Merkezi'dir. Kurum adres/telefonları (Büyükelçilik, Eğitim Müşavirliği, YEE, TİKA) yayına alınmadan önce resmî sayfalardan doğrulanmalıdır. Resmî tatiller sabit tarihli günlerdir; Ramazan Bayramı ve Ortodoks Paskalya değişkendir.

## Yerelde çalıştırma

Depoyu indirip `index.html` dosyasını tarayıcıda açmak yeterli.

```bash
git clone https://github.com/fwpxpxzxkg-jpg/uskup-ogrenci.git
cd uskup-ogrenci
start index.html
```

## Kapsam

Bu bir **arayüz prototipidir**: veriler dosyanın içinde sabittir, arka uç veya gerçek sipariş/indirme akışı yoktur. Amaç akışın ve tasarımın uçtan uca denenebilmesidir.

---

*A single-file, dependency-free mobile app prototype for international students in Skopje: course archive, residence-permit paperwork checklists, rental listings and food ordering. Vanilla JS, hand-drawn SVG maps, no build step.*
