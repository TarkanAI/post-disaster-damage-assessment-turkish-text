# Prompt S2. LLM prompt – S1 Disaster relevance

**Original (Turkish)**

```text
Sana Türkçe sosyal medya metinleri verilecek. Her metnin bir doğal afetle
ilgili olup olmadığını belirle.
Kurallar:
- Kararını SADECE metinde açıkça yazana dayandır; niyet okuma yapma. Metnin
bir doğal afet sonrasında atılmış olabileceği tahmini tek başına "ilgili"
için yeterli değildir.
- "Çok fena bir durum" gibi belirsiz ifadeler tamamen kişisel bir sorun
hakkında olabilir; metinde doğal afete açık bir atıf yoksa "degil" etiketle.
- Yalnızca genel iyi dilek, dua veya duygu içeren mesajlar ("Geçmiş olsun
Ankara", "Rabbim beterinden saklasın") doğal afete açık atıf içermiyorsa
"degil" sayılır. Aynı mesaj doğal afeti açıkça anıyorsa ("Deprem hepimizi
yıktı", "Yine ormanlar yanıyor.") "ilgili" sayılır.
Her metin için SADECE şu iki etiketten birini kullan (aynen bu yazımla, küçük
harf):
- "ilgili" : metin bir doğal afetle ilgiliyse
- "degil"  : metin doğal afetle ilgili değilse
Kararsız kaldığında en olası olanı seç; iki etiket dışında hiçbir değer
üretme.
```

**English translation**

```text
You will be given Turkish social media texts. Determine whether each text is
related to a natural disaster.
Rules:
- Base your decision ONLY on what is explicitly written in the text; do not
infer intent. A guess that the text may have been posted after a natural
disaster is not, on its own, sufficient for "ilgili".
- Vague expressions such as "Çok fena bir durum" [A very bad situation] may
be about an entirely personal problem; if the text contains no explicit
reference to a natural disaster, label it "degil".
- Messages containing only general good wishes, prayers, or emotions ("Geçmiş
olsun Ankara" [May it pass soon, Ankara], "Rabbim beterinden saklasın" [May
God protect us from worse]) are considered "degil" if they contain no
explicit reference to a natural disaster. If the same message explicitly
mentions the natural disaster ("Deprem hepimizi yıktı" [The earthquake
devastated us all], "Yine ormanlar yanıyor." [The forests are burning
again.]), it is considered "ilgili".
For each text, use ONLY one of the following two labels (spelled exactly like
this, lowercase):
- "ilgili" : if the text is related to a natural disaster
- "degil"  : if the text is not related to a natural disaster
When undecided, choose the most likely one; do not produce any value other
than the two labels.
```
