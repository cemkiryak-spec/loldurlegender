# Efsaneye Tırmanış

**League of Legends**, **Valorant**, **The Witcher 3**, **Crysis** serisi ve **Rainbow Six Siege** oyunlarının hikâyeleri, karakterleri ve dünyaları üzerine bir bilgi yarışması oyunu.

Zorlaşan 15 soruyu cevaplayarak 100 TL'den 1.000.000 TL'ye uzanan ödül merdivenini tırman.

## Nasıl oynanır

`index.html` dosyasını herhangi bir modern tarayıcıda aç. Kurulum veya sunucu gerekmez.

- **Kategori:** beş oyun birden ya da tek bir oyun.
- **Zorluk:**
  - **Normal:** 5 kolay, 5 orta, 5 zor soru.
  - **Zor:** 5 orta soruyla başlar, son 10 soru zor.
  - **Hikâye Kurdu:** 5 zor soruyla başlar, ardından seriyi en ince ayrıntısına kadar bilenlere yönelik 10 hikâye kurdu sorusu gelir.
- **Son karar:** bir şıkka tıkla, sonra tekrar tıkla ya da **Son kararım** düğmesine bas. Klavyede **A–D** (veya **1–4**) şık seçer, **Enter** kilitler.
- **Baraj soruları:** 5. soruyu (1.000 TL) ve 10. soruyu (32.000 TL) geçersen, sonradan yanlış yapsan bile o para senindir.
- **Çekilme:** cevabını kilitlemeden önce kazandığın parayla yarışmadan çekilebilirsin.
- **Süre sınırı (isteğe bağlı):** 1–5. sorular 30 sn, 6–10. sorular 45 sn, 11–15. sorularda süre yok.

### Jokerler (her biri bir kez)

| Joker | Ne yapar |
| --- | --- |
| Yarı Yarıya | İki yanlış şıkkı siler. |
| Sohbete Sor | Her seferinde farklı bir yayına sorar. Hikâye kanalı zor sorularda iyidir, hayran yayınları kendi oyunlarında güçlüdür, trol izleyiciler ise seni yanıltabilir. |
| Takım Arkadaşını Ara | 17 kişilik bir listeden her seferinde farklı üç kişi gelir. Kartlarında kim olduklarını, hangi oyunu bildiklerini ve nasıl davrandıklarını görürsün. |

Takım arkadaşları birbirinden farklı davranır. Örneğin:

- Uzmanlar kendi oyunlarında çok isabetlidir.
- Hikâye kurtları zor sorularda parlar.
- Kendinden emin olanlar hep "yüzde yüz" der ama yanılabilir.
- Temkinli olanlar iki şık söyler.
- Eleme ustası cevabı söylemez, yanlışları eler.
- Speedrunner saniyeler içinde cevaplar.
- Şakacı kuzen ve oyunlardan anlamayan teyze ise tamamen şansa kalmıştır.

### Oyuna özel arayüz

Her oyunun kendi teması vardır: renkler, başlık yazı tipi, arka plan deseni ve doğru/yanlış mesajları değişir.

| Oyun | Tema |
| --- | --- |
| League of Legends | Hextech altını ve altıgen desen. "Zafer!" / "Yenilgi" |
| Valorant | Kırmızı, keskin açılı kesimler. "Raunt senin!" / "Raunt kaybedildi" |
| The Witcher 3 | Gümüş ve kitap tarzı yazı tipi. "Kontrat tamamlandı" / "Kılıcın ıskaladı" |
| Crysis | Yeşil Nanosuit HUD'u ve tarama çizgileri. "Maksimum isabet!" / "Zırh delindi" |
| Rainbow Six Siege | Mavi taktik ızgara ve uyarı şeridi. "Hedef etkisiz" / "Operatör düştü" |

Başlangıç ekranında kategori seçince tema hemen değişir. Karışık modda tema her soruda o sorunun oyununa geçer.

Her temanın dört renkli bir paleti vardır: şık harfleri (A, B, C, D) farklı renklerdedir. Arka planda renk bulutları yavaşça süzülür, soru kartı oyunun renginde parlar. Doğru cevapta konfeti patlar, barajlarda ve milyon sorusunda daha büyüğü.

## Soru bankası

366 soru: 132'si zor, 78'i hikâye kurdu seviyesinde. 35'i **replik sorusu**: ekranda bir karakterin ünlü repliği orijinal İngilizcesiyle ve Türkçe çevirisiyle görünür, sen de kime ait olduğunu bulursun (ör. *“Captain Teemo on duty!”*, *“Get out of my way!”*, *“Wind's howling.”*). Sorular oyunların hikâyesine, karakterlerine ve dünyasına odaklanır: Runeterra ve Arcane, Valorant Protokolü ve Ayna Dünya, Geralt ve Ciri'nin yolculuğu, Nanosuit ve Ceph savaşı, Team Rainbow, operatörler ve Rainbow Six Extraction. Her cevaptan sonra iki kart açılır: **Bu soru hakkında** kısa bir not ve o oyundan **Rastgele bilgi**. Rastgele bilgiler “Perde arkası”, “Gizli detay”, “Hayran kültürü”, “Rekor”, “Sayılarla” ve “Ses ve müzik” başlıklarıyla gelir ve o oyunun bütün bilgileri gösterilmeden tekrar etmez.

- **Tekrar yok:** Oyun önce hiç görmediğin soruları, sonra en uzun süredir görmediklerini sorar. Bir oyunun bir zorluk seviyesindeki bütün sorular bitmeden aynı soru tekrar gelmez. Kategori kartları, seçili zorlukta kaç soru olduğunu ve kaçının yeni olduğunu gösterir.
- **Hangi oyun?** Her sorunun üstünde, oyunun renginde bir etiket vardır: oyunun kısaltması, adı ve sorunun ilgili olduğu bölüm (ör. *TW3 · The Witcher 3 · Blood and Wine*, *LoL · League of Legends · Arcane*). Karışık modda oyun değiştiğinde etiket kısa bir animasyonla dikkat çeker.
- Her sorunun yanlış şıkları da kendi oyununun dünyasından seçilir; başka bir oyundan isim karışmaz.

Soru eklemek için `index.html` içindeki `RAW` dizisine satır ekle:

```js
["val", 3, "Soru metni?", "Doğru cevap", "Yanlış 1", "Yanlış 2", "Yanlış 3", "Cevaptan sonra gösterilecek bilgi.", "Ajanlar"],
["val", 2, "Bu replik hangi ajana ait?", "Jett", "Neon", "Raze", "Reyna", "Bilgi notu.", "Replik", "Get out of my way!", "Çekilin yolumdan!"],
```

- Oyun kimlikleri: `lol`, `val`, `witcher`, `crysis`, `siege`.
- Zorluk: `1` (kolay), `2` (orta), `3` (zor) veya `4` (hikâye kurdu).
- Son alan, sorunun üstündeki etikette görünen bağlamdır (ör. `Arcane`, `Crysis 2`, `Blood and Wine`).
- Yanlış şıkları sorunun kendi oyunundan seç.
- Replik sorularında son iki alan replik ve Türkçe çevirisidir.
- Rastgele bilgiler `FUN` nesnesinde, oyun başına `["etiket", "bilgi"]` satırları olarak durur.
- Şıklar oyun sırasında karıştırılır.

Kategori ve zorluk başına rekorların ve ayarların tarayıcının yerel depolamasında saklanır.

---

Hayran yapımı bir bilgi yarışmasıdır. Riot Games, CD Projekt Red, Crytek, Electronic Arts veya Ubisoft ile bağlantısı yoktur.
