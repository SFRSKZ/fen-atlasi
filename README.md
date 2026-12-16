# Fen Laboratuvarı & Fen Atlası

Ortaokul fen bilimleri için tek dosyalık, çevrimdışı, etkileşimli bir öğrenme uygulaması. Tek bir `index.html` dosyasından oluşur; harici kütüphane, font, resim veya ağ bağlantısı gerektirmez.

## Nasıl açılır?

`index.html` dosyasına çift tıklayın (veya tarayıcıda açın). Kurulum gerekmez.

- Masaüstü tarayıcılar (Chrome, Edge, Firefox) önerilir.
- Pardus / Linux dağıtımlarındaki güncel tarayıcılarla uyumludur.
- Tamamen çevrimdışı çalışır; internet bağlantısı gerekmez.

## İki bölüm

### Fen Atlası (varsayılan görünüm)

5–8. sınıf MEB Fen Bilimleri ünite başlıklarına göre düzenlenmiş **28 ünite**, **42 interaktif ve animasyonlu anlatım modülü**:

| Sınıf | Modül sayısı | Kapsam |
|---|---|---|
| 5. sınıf | 9 | Ay'ın evreleri, kuvvet ve sürtünme, hücre, destek-hareket, ışık ve gölge, tanecikler ve hâller, ısı alışverişi, basit devre, geri dönüşüm |
| 6. sınıf | 12 | Güneş sistemi ve tutulmalar, bileşke kuvvet, çimlenme, sinir sistemi ve iç salgı bezleri, yansıma ve aynalar, renkler, yoğunluk, erime-donma-kaynama, genleşme, iletkenlik ve direnç, biyoçeşitlilik |
| 7. sınıf | 9 | Yıldızların yaşamı ve evren, iş-enerji ve korunum, vücut sistemleri, kırılma ve mercekler, atomun yapısı, karışımlar ve ayırma, elektriklenme, besin zinciri, su ayak izi |
| 8. sınıf | 12 | Mevsimler ve eksen eğikliği, kaldıraçta denge, makaralar ve basit makineler, DNA ve bölünmeler, kalıtım ve çaprazlama, ses, periyodik tablo, fiziksel/kimyasal değişimler, asitler-bazlar ve pH, seri/paralel devreler, fotosentez ve solunum, madde döngüleri ve iklim değişikliği |

Her modülde: canlı sahne (Canvas 2D), panelden veya sahneden değiştirilebilen kontroller, canlı gözlem (telemetri), kısa anlatım, formüller ve anahtar kavramlar bulunur.

### Deney Tezgâhı (3B laboratuvar)

WebGL ile çizilen üç etkileşimli 3B deney (WebGL2, gerekirse WebGL1'e geri düşer):

1. **Elektrik Devresi** — pil, ampul, anahtar, direnç; akım ve gerilim gözlemi.
2. **Optik** — ışık kaynağı, ince kenarlı mercek, ekran; gerçek ve sanal görüntü.
3. **Kuvvet ve Hareket** — araba, kuvvet, sürtünme ve ivme.

### Öğretmen Modu

Üst bardaki **Öğretmen Modu** düğmesi her iki görünümde de çalışır: Deney Tezgâhı'nda ek parametre sürgülerini, Fen Atlası'nda "Öğretmen Notu" kartını (tartışma sorusu ve cevabı) açar.

## Erişilebilirlik ve tasarım

- Tüm panel kontrolleri gerçek `input` / `button` öğeleridir; klavye ile kullanılabilir.
- `prefers-reduced-motion` tercihine saygı gösterir.
- Türkçe ondalık virgül, sıcak kâğıt/mürekkep paleti, serif başlık + sans gövde.
- Emoji ve harici bağımlılık yoktur.

## Teknik notlar

- Tek dosya: HTML + CSS + JavaScript (Canvas 2D ve WebGL) `index.html` içinde gömülüdür.
- Fen Atlası çekirdeği `window.FenAtlas` API'siyle modül kaydı yapar (`registerPack`); modüller ayrı script blokları hâlinde aynı dosyadadır.
- 3B sahneler prosedürel geometri ve dokularla çalışır; harici model veya doku dosyası yoktur.

## Tarayıcı uyumluluğu

- Canvas 2D ve WebGL destekleyen güncel Chrome, Edge, Firefox ve Safari sürümleri.
- Ekran boyutları: 1366×768, 1024×768 ve 1920×1080 için düzenlenmiştir; dar ekranlarda (telefon ~390 px) panel sahnenin altına kayar ve sayfa dikey kaydırılabilir.
