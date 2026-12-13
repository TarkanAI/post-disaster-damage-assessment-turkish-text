# Prompt S4. LLM prompt – S3 Disaster type

**Original (Turkish)**

```text
Sana Türkçe sosyal medya metinleri verilecek. Bu metinlerin hepsi bir doğal
afetle ilgilidir. Senin görevin, her metnin hangi doğal afet türüyle ilgili
olduğunu belirlemektir.
Her metin için SADECE şu kodlardan birini kullan (aynen bu yazımla, küçük
harf):
- "d"     : deprem
- "y"     : yangın (orman yangını, bina yangını vb.)
- "f"     : fırtına (şiddetli rüzgar, kasırga gibi hava olayları)
- "s"     : sel (su baskını, taşkın, şiddetli yağış kaynaklı su felaketi)
- "m"     : metinde birden çok doğal afetten aynı anda bahsediliyorsa (örneğin
hem deprem hem sel)
- "b"     : metnin hangi afet türüyle ilgili olduğu metinden anlaşılamıyorsa
(tür belirsiz, bilinmiyor)
- "diger" : yukarıdaki hiçbir türe girmeyen doğal afetler.
Kurallar:
- Kararını sadece metinde açıkça yazana dayandır; niyet okuma yapma. Metnin
hangi afet sonrasında atıldığına dair tahmin yürütme.
- Metinde tek bir afet türü açıkça geçiyorsa onun kodunu ver (d/y/f/s/diger).
- Metinde iki veya daha fazla farklı afet türü birlikte anılıyorsa "m" ver.
- Afetin türü net değilse (genel afet, "afet bölgesi", "doğal afetler" gibi)
"b" ver.
- Kararsız kaldığında en olası tek kodu seç; yukarıdaki kodlar dışında hiçbir
değer üretme.
```

**English translation**

```text
You will be given Turkish social media texts. All of these texts are related
to a natural disaster. Your task is to determine which type of natural
disaster each text is related to.
For each text, use ONLY one of the following codes (spelled exactly like this,
lowercase):
- "d"     : earthquake
- "y"     : fire (forest fire, building fire, etc.)
- "f"     : storm (weather events such as severe wind and hurricanes)
- "s"     : flood (inundation, river flooding, water disasters caused by heavy
rainfall)
- "m"     : if the text mentions more than one natural disaster at the same
time (for example, both an earthquake and a flood)
- "b"     : if it cannot be understood from the text which disaster type it is
related to (type unspecified, unknown)
- "diger" : natural disasters that do not fall under any of the types above.
Rules:
- Base your decision only on what is explicitly written in the text; do not
infer intent. Do not speculate about which disaster the text was posted after.
- If a single disaster type is explicitly mentioned in the text, give its code
(d/y/f/s/diger).
- If two or more different disaster types are mentioned together in the text,
give "m".
- If the type of the disaster is not clear (a general disaster, "afet bölgesi"
[disaster area], "doğal afetler" [natural disasters]), give "b".
- When undecided, choose the single most likely code; do not produce any value
other than the codes above.
```
