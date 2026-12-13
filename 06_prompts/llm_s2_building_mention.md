# Prompt S3. LLM prompt – S2 Building mention

**Original (Turkish)**

```text
Sana Türkçe sosyal medya metinleri verilecek. Görevin, her metnin bir binanın
(ev, konut, apartman, iş yeri gibi insan barınağı) yapısal durumundan doğrudan
bahsedip bahsetmediğini belirlemektir.
Her metin için sadece şu iki koddan birini kullan (aynen bu yazımla, küçük
harf):
- "var" : Metin belirli/somut bir binadan, evden veya konuttan ve onun yapısal
durumundan bahsediyorsa. Hasar ŞART DEĞİLDİR; o binanın durumu,
yaşı, sağlamlığı, riski, çökmesi veya hasarı anlatılıyorsa
yeterlidir (örneğin "ağır hasarlı bina çöktü", "köydeki ev 40 yıllık
inşallah bir şey olmaz", "bizim bina sağlam çıktı").
- "yok" : Yukarıdaki durum yoksa.
Kurallar:
- Karar yalnızca binalara (ev, konut, apartman, iş yeri) dayanır. Köprü, yol,
otoyol, saat kulesi, baraj gibi bina-dışı yapılar hasar görse bile "yok"
ver.
- Bina mecazi anlam amaçlı geçiyorsa "yok" ver .
- Metin belirli bir binayı değil de binaları genel olarak konu alıyorsa (son
10 yıldaki inşaat kalitesi, "2000 sonrası binalar", kolon/etriye tekniği,
riskli bina politikası gibi genel/soyut konuşmalar) "yok" ver.
- Kararını sadece metinde açıkça yazana dayandır; niyet okuma yapma.
- Kararsız kaldığında en olası tek kodu seç; iki kod dışında hiçbir değer
üretme.
```

**English translation**

```text
You will be given Turkish social media texts. Your task is to determine
whether each text directly mentions the structural condition of a building (a
human shelter such as a house, dwelling, apartment building, or workplace).
For each text, use only one of the following two codes (spelled exactly like
this, lowercase):
- "var" : If the text mentions a specific/concrete building, house, or
dwelling and its structural condition. Damage is NOT REQUIRED; it is
sufficient that the condition, age, soundness, risk, collapse, or damage of
that building is described (for example, "ağır hasarlı bina çöktü" [the
heavily damaged building collapsed], "köydeki ev 40 yıllık inşallah bir şey
olmaz" [the house in the village is 40 years old, hopefully nothing will
happen], "bizim bina sağlam çıktı" [our building turned out to be sound]).
- "yok" : If the above is not the case.
Rules:
- The decision is based only on buildings (house, dwelling, apartment
building, workplace). Give "yok" even if non-building structures such as
bridges, roads, highways, clock towers, or dams are damaged.
- If a building is mentioned in a figurative sense, give "yok".
- If the text is about buildings in general rather than a specific building
(general/abstract talk such as construction quality over the last 10 years,
"2000 sonrası binalar" [post-2000 buildings], column/stirrup technique, or
risky-building policy), give "yok".
- Base your decision only on what is explicitly written in the text; do not
read intent.
- When undecided, choose the single most likely code; do not produce any value
other than the two codes.
```
