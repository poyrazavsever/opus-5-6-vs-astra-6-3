# KUZEY: "Kuzey burada"

24 saniye · 16:9 · konuşma yok · **film teslim edildi: [reklam.mp4](reklam.mp4)**

**Fikir:** Rüzgârsız, kavurucu bir öğlende kasabadaki her şey aynı yöne dönmeye başlar, çünkü kuzey artık bir çatıda duran soğuk kahve kutusudur.

**Görüntü dili:** Güneşten solmuş kireç beyazı ve kiremit tonlarında, kameranın hiç kıpırdamadığı sade kadrajlar; karedeki en doygun renkler kutunun yeşili ve turuncu bandıdır.

**Neden bu fikir:** İncelediğim uzun süreli reklamlar çoğunlukla bardağa dökmeyle açılıyor, sonra doldurmayı, canlanan birini ya da bir şakayı gösteriyor. Hiçbirinde olayı ürünün adı başlatmıyor. Bizde dökme, buzlu bardak ve sıçrama yok.

## Çekim listesi

| # | Saniye | Görüntü | Ses |
|---|---|---|---|
| 1 | 0–2 | Yakın plan: çatıda paslı, ok biçimli bir rüzgâr gülü. Yaprak kımıldamıyor. Ok birden sağa döner ve kilitlenir. | Ağustosböceği, metal gıcırtısı, "tak" |
| 2 | 2–5 | Balkonda ayçiçekleri güneşe sırtını döner; hepsi sağa bakar. | Sap hışırtısı, ilk bas nota |
| 3 | 5–8 | Avluda çamaşırlar rüzgâr yokken sağa doğru yatay kalkar. Öndeki kedi de başını sağa çevirir. | Kumaş gerilmesi, ritim başlar |
| 4 | 8–11,5 | Düz bir teras. Rüzgâr gülü tamir eden, 40'larında bir kadın usta. Sağdaki alçak duvarda KUZEY kutusu; arkadaki çatılarda bütün oklar kutuyu gösterir. Usta fark eder. | Müzik bir an askıda kalır |
| 5 | 11,5–16 | Usta kutuyu duvarın soluna kaydırır, oklar sola döner. Sağa kaydırır, oklar sağa döner. Hafifçe güler. | Her dönüş müziğin bir vuruşu |
| 6 | 16–19,5 | Kutuyu açar ve içer. Filmin ilk esintisi saçını kaldırır, oklar gevşer. | Sessizlik, "tık-fıss", sonra rüzgâr ve müziğin tamamı |
| 7 | 19,5–24 | Kutu duvarda, önden ve yakın. Arkada bulanık çatılar, bütün oklar yeniden kutuya döner. Son 3 saniye kutu sabit ve net. Yanında küçük yazı: **Kuzey burada.** | Son "tak", tek uzun nota |

**Müzik:** Sözsüz; gıcırtı ve "tak" seslerinden kurulan kuru bir ritim, kutu açılınca sıcak bas ve telli çalgıyla açılır.
**Oyuncu:** Tek kişi, tamamen hayali; gerçek bir kişiye benzetilmez, gerçek kişi fotoğrafı kullanılmaz.

## Üretim ve bütçe

Muse Video 2, 720p, saniyesi 1 kredi, en kısa klip 4 saniye. Kutu her kutulu çekimde `kuzey.jpg` referansıyla üretilir. Usta ve mekân, beğenilen ilk klipten alınan karelerle sabit tutulur. Kurgu, yazı ve ses miksi ffmpeg ile yapılır.

| Kalem | Kredi |
|---|---|
| 7 çekim (4+4+4+5+6+5+6 = 34 sn), ikişer deneme | 68 |
| Müzik, 2 deneme | 7,6 |
| Ses efektleri, 3 adet 5 saniyelik | 7,2 |
| Yeniden çekim payı | 37,2 |
| **Üst sınır** | **120** |

Fiyatlar referanssız sorguyla alındı; ilk çekimden önce referanslı fiyatı yeniden kontrol ederim. Toplam 120'yi aşmaz.

**Riskler:**
- **5. çekim:** Oklar kutuyu birlikte izlemezse sol ve sağ konumu iki ayrı klip olarak üretip dönüş anında keserim.
- **7. çekim:** Kutudaki yazı bozulursa Muse'un ürettiği arka planın üstüne `kuzey.jpg`'deki gerçek kutuyu yerleştiririm.
