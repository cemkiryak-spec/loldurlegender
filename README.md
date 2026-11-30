# Efsaneye Tırmanış

**League of Legends**, **Valorant**, **The Witcher 3**, **Crysis** serisi ve **Rainbow Six Siege** hakkında bir bilgi yarışması oyunu.

Zorlaşan 15 soruyu cevaplayarak 100 TL'den 1.000.000 TL'ye uzanan ödül merdivenini tırman.

## Nasıl oynanır

`index.html` dosyasını herhangi bir modern tarayıcıda aç. Kurulum veya sunucu gerekmez.

- **Kategori:** beş oyun birden ya da tek bir oyun.
- **Zorluk:**
  - **Normal:** 5 kolay, 5 orta, 5 zor soru.
  - **Zor:** 5 orta soruyla başlar, son 10 soru zor.
- **Son karar:** bir şıkka tıkla, sonra tekrar tıkla ya da **Son kararım** düğmesine bas. Klavyede **A–D** (veya **1–4**) şık seçer, **Enter** kilitler.
- **Baraj soruları:** 5. soruyu (1.000 TL) ve 10. soruyu (32.000 TL) geçersen, sonradan yanlış yapsan bile o para senindir.
- **Çekilme:** cevabını kilitlemeden önce kazandığın parayla yarışmadan çekilebilirsin.
- **Süre sınırı (isteğe bağlı):** 1–5. sorular 30 sn, 6–10. sorular 45 sn, 11–15. sorularda süre yok. Beyin fırtınası sorularına 15 sn ek süre verilir.

### Jokerler (her biri bir kez)

| Joker | Ne yapar |
| --- | --- |
| Yarı Yarıya | İki yanlış şıkkı siler. |
| Sohbete Sor | Yayındaki izleyicileri oylatır. Kolay sorularda güvenilir, zor sorularda yanılabilir. |
| Takım Arkadaşını Ara | Nova (League/Valorant), Moss (Witcher) veya Kilo (Crysis/Siege). Herkes en iyi kendi oyununu bilir. |

### Beyin fırtınası soruları

Ampul simgeli sorular bilgiyle mantığı birleştirir: olayları sıraya koymak, oyun kurallarından hesap yapmak, "hangisi değildir" soruları gibi. Her orta ve zor aşamada en az bir beyin fırtınası sorusu çıkar.

## Soru bankası

189 soru: 87 zor ve 36 beyin fırtınası sorusu. Her sorudan sonra kısa bir bilgi notu gösterilir. Yakın zamanda gördüğün sorular sonraki oyunlarda daha az çıkar.

Soru eklemek için `index.html` içindeki `RAW` dizisine satır ekle:

```js
["val", 3, "Soru metni?", "Doğru cevap", "Yanlış 1", "Yanlış 2", "Yanlış 3", "Cevaptan sonra gösterilecek bilgi.", 1],
```

- Oyun kimlikleri: `lol`, `val`, `witcher`, `crysis`, `siege`.
- Zorluk: `1` (kolay), `2` (orta) veya `3` (zor).
- Sondaki `1` soruyu beyin fırtınası olarak işaretler; normal sorularda bu değeri yazma.
- Şıklar oyun sırasında karıştırılır.

Kategori ve zorluk başına rekorların ve ayarların tarayıcının yerel depolamasında saklanır.

---

Hayran yapımı bir bilgi yarışmasıdır. Riot Games, CD Projekt Red, Crytek, Electronic Arts veya Ubisoft ile bağlantısı yoktur.
