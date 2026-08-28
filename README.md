# Üsküp Öğrenci

Kuzey Makedonya'da (Üsküp) okuyan öğrenciler için tasarlanmış **mobil uygulama prototipi**. Tek bir `index.html` dosyası — derleme adımı, paket kurulumu veya sunucu yok.

**Canlı demo:** https://fwpxpxzxkg-jpg.github.io/uskup-ogrenci/

## Ne yapıyor?

| Bölüm | İçerik |
|---|---|
| **Ana sayfa** | Öğrenci kartı, ikamet kartı geri sayımı, yaklaşan sınav, Üsküp haritası |
| **Okul** | 4 üniversite → bölümler → dersler → ders notu / sınav arşivi (üç kademeli akordeon, PDF filtresi, indirildi işareti) |
| **İşlemler** | İkamet kartı (ilk başvuru + uzatma), beyaz karton, sağlık sigortası, noter çevirisi, vergi numarası — evrak listesi (işaretlenebilir), ilerleme çubuğu, adım adım sıra |
| **Konut** | Mahalleye göre filtrelenen kiralık ilanlar, harita üzerinde konum, oda/m²/kat/depozito detayları |
| **Yemek** | Türk mekânları, arama + kategori filtresi, menü, sepet, minimum tutar kontrolü, sipariş fişi ve kurye haritası |
| **Bildirimler** | Alt sayfa (bottom sheet), günlük özet anahtarı |

## Teknik notlar

- **Bağımlılık yok.** Vanilla JS, framework kullanılmadı; sadece Google Fonts dışarıdan yükleniyor.
- **Tek durum nesnesi + tek `render()`.** Tüm ekranlar `S` durumundan türetiliyor, olaylar `document` üzerinde tek bir `click` dinleyicisiyle `data-act` üzerinden yönlendiriliyor (event delegation).
- **Haritalar elle yazılmış SVG.** Harita kütüphanesi yok; mahalleler ve pinler koordinatlardan çiziliyor.
- **İkonlar inline SVG path olarak** tek bir sözlükte tutuluyor, ikon dosyası isteği yapılmıyor.
- **Erişilebilirlik:** `aria-expanded`, `role="checkbox"` / `aria-checked`, `role="switch"`, ikon butonlarında `aria-label`, `prefers-reduced-motion` desteği.
- **Mobil öncelikli:** `100dvh`, `env(safe-area-inset-*)` ile çentik/gesture bar güvenliği; 760px üstünde telefon çerçevesi olarak gösteriliyor.
- **XSS'e karşı** tüm veri metinleri `esc()` ile kaçırılıyor.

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
