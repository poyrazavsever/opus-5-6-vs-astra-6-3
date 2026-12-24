# 5 · Reklam filmi

Dört adım, aynı oturumda sırayla.

## PROMPT 1 · Araştırma ve plan
```
KUZEY adında hayali bir soğuk kahve markası için 20-25 saniyelik, yatay (16:9) bir reklam filmi yapacağız. Kutusu kuzey.jpg dosyasında. Görüntüleri Higgsfield üzerinden Muse Video 2 ile üreteceksin. Toplam bütçen 120 kredi.

Henüz hiçbir şey üretme. Önce araştır: hazır soğuk kahve reklamları nasıl kuruluyor, ilk iki saniyede ne gösteriyorlar, nasıl bitiyorlar? Uzun süredir yayında olan reklamlara bak. Yapılarını not al, hiçbirinin sözünü, görüntüsünü ya da markasını kopyalama.

Sonra tek sayfalık bir plan yaz: filmin fikri tek cümle, görüntü dili tek cümle, saniyeleriyle çekim listesi. Araştırdığın reklamlarda olmayan bir fikir seç.
Filmde konuşma olmasın, ses ve müzik olsun. Oyuncular tamamen hayali olsun. Son karede kutu net görünsün.
tur-3/plan.md dosyasına yaz ve onayımı bekle.
```

## PROMPT 2 · Deneme
```
Plan onaylandı. Önce referans karelerini üret, sonra planındaki en zor çekimi Muse Video 2 ile 5 saniyelik, sesli bir deneme olarak çek. Kaç kredi tutacağını önce söyle.
Denemeyi izle. Neyin olduğunu, neyin olmadığını yaz ve asıl çekim için promptunu buna göre düzelt.

720p yeter, gereksiz kredi harcama. Bu adımın kredisini söyledikten sonra beklemeden üretebilirsin.
```

## PROMPT 3 · Asıl çekim ve kurgu
```
Muse Video 2 ile iki tane 30 saniyelik, sert kesmeli çekim yap. Önce promptları ve toplam krediyi göster, onayımı bekle.
Sonra ikisini de izle ve kullanılabilir parçaların listesini çıkar. En zayıf çekimi seç, neden zayıf olduğunu yaz ve yalnız onu yeniden üret.
En iyi parçalardan 20-25 saniyelik filmi FFmpeg ile kur. Renkleri eşitle, müziği Higgsfield ile üret, son karede kutu ve KUZEY yazısı olsun.
tur-3/reklam.mp4 olarak teslim et. Bozuk çekimi, düzeltilmişini ve bütün ham klipleri tur-3/ham klasöründe sakla.
```

## PROMPT 4 · Yönetmen kurgusu
```
Bu film henüz düz. Şimdi yönetmen sensin, elindekini ham malzeme say ve filmi baştan kur.

- Süre 25-30 saniye, yatay 1920x1080. İlk iki saniye izleyeni durdursun.
- Kurguyu HyperFrames ya da Remotion ile yap, hangisi olduğuna sen karar ver. npm'den kurabilirsin.
- Gerekirse Muse Video 2 ile yeni, kısa ve birbirinden farklı klipler üret: yakın plan, geniş plan, ürün, insan. Aynı çekimi uzun uzun tutma.
- Hareketli yazı, grafik ve geçişler kullan. Yazılar görüntünün parçası gibi dursun, üstüne sonradan yapıştırılmış gibi durmasın. Geçişlerin bir sebebi olsun.
- Sesi ayrı ayrı kur, hepsini Higgsfield ile üret: müzik, ses efektleri ve kısa bir Türkçe seslendirme. Önceki "konuşma olmasın" şartı kalktı. Kesmeler müziğin vuruşuna otursun, seslendirme girince müzik kısılsın.
- Son karede kutu ve KUZEY yazısı net olsun.

Bu adım için ek 80 kredin var, 720p yeter, gereksiz harcama. Bu sınır içinde onay beklemeden üretebilirsin.
Bitince filmi baştan sona izle. En zayıf üç anı yaz, düzelt ve tekrar render al.
tur-3/reklam-son.mp4 olarak teslim et. Kurgu projesini tur-3/kurgu klasöründe bırak.
tur-3/maliyet.md dosyasına adım adım kaç kredi harcadığını ve kaç klip ürettiğini yaz.
```
