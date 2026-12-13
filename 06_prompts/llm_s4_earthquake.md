# Prompt S5. LLM prompt – S4 Damage level (earthquake)

**Original (Turkish)**

```text
Sana, bir binanın deprem sonrası yapısal durumundan bahseden Türkçe sosyal
medya metinleri verilecek. Görevin, her metinde anlatılan binanın hasar
seviyesini aşağıdaki 5 seviyeden birine atamaktır.
Her metin için sadece şu beş koddan birini kullan (aynen bu yazımla, küçük
harf, Türkçe karakter yok):
- "hasarsiz" : Hasarsız / İhmal Edilebilir
- "hafif"    : Hafif Hasar
- "orta"     : Orta Hasar
- "agir"     : Ağır Hasar
- "yikim"    : Yıkım / Yıkılmak Üzere
Seviyeleri aşağıdaki hasar tablosuna göre belirle. Her seviyenin altında, yapı
elemanlarının o seviyedeki durumu verilmiştir.
=== hasarsiz (Hasarsız / İhmal Edilebilir) ===
- Taşıyıcı Sistem: Gözle görülür hasar yok
- Kolonlar: Çatlak veya deformasyon yok
- Kirişler: Çatlak veya sehim yok
- Döşemeler: Çatlak veya sehim yok
- Perde Duvarlar: Hasar yok
- Merdiven: Hasar yok
- Balkonlar: Hasar yok
- Duvarlar: Gözle görülür çatlak yok
- Köşe Birleşimleri: Ayrılma yok
- Çatı: Hasar yok
- Bacalar: Çok ince çatlaklar olabilir
- Bağlantı Noktaları: Hasar yok
- Cephe Elemanları: Hasar yok
- Zemin Bağlantıları: Hasar yok
=== hafif (Hafif Hasar) ===
- Taşıyıcı Sistem: Genel olarak sağlam, fonksiyonunu koruyor
- Kolonlar: İnce çatlaklar olabilir, özellikle kolon-kiriş birleşim
bölgelerinde
- Kirişler: İnce çatlaklar, özellikle mesnet bölgelerinde, çok hafif sehim
olabilir
- Döşemeler: Hafif çatlaklar
- Perde Duvarlar: İnce çatlaklar olabilir
- Merdiven: İnce çatlaklar olabilir
- Balkonlar: Hafif çatlaklar, özellikle birleşim noktalarında
- Duvarlar: İnce çatlaklar, özellikle pencere ve kapı kenarlarında
- Köşe Birleşimleri: Çok hafif ayrılmalar olabilir
- Çatı: Kiremitlerde hafif kaymalar, ahşap elemanlarda küçük çatlaklar
- Bacalar: Belirgin çatlaklar, küçük parça düşmeleri
- Bağlantı Noktaları: Cıvatalarda çok hafif gevşeme olabilir
- Cephe Elemanları: Hafif çatlaklar ve ayrılmalar
- Zemin Bağlantıları: Ankraj civatasında hafif gevşeme olabilir
=== orta (Orta Hasar) ===
- Taşıyıcı Sistem: Hasar görmüş ancak hala ayakta, onarım gerektirir
- Kolonlar: Belirgin çatlaklar, özellikle alt ve üst uçlarda. Bazı kolonlarda
beton dökülmeleri ve donatı açığa çıkması. Bazı kolonlarda
burkulma (özellikle alt katlarda)
- Kirişler: Geniş çatlaklar, özellikle mesnet bölgelerinde. Etriye sıklaşmayan
bölgelerde beton dökülmeleri, belirgin sehim
- Döşemeler: Belirgin çatlaklar, küçük sehimler
- Perde Duvarlar: Diagonal çatlaklar, köşelerde ezilmeler
- Merdiven: Belirgin çatlaklar, basamaklarda kırılmalar
- Balkonlar: Geniş çatlaklar, konsollarda belirgin sehim
- Duvarlar: Geniş çatlaklar, diagonal çatlaklar, düzlem dışı deformasyonlar
- Köşe Birleşimleri: Belirgin ayrılmalar
- Çatı: Kısmi çökme, elemanlarda kırılmalar, örtü malzemesinin büyük kısmının
kayması
- Bacalar: Kısmi yıkılma, üst kısımlarda devrilme
- Bağlantı Noktaları: Bazı cıvatalarda kopma, kaynaklı birleşimlerde çatlaklar
- Cephe Elemanları: Kısmi düşmeler, bağlantı noktalarında ayrılmalar
- Zemin Bağlantıları: Ankraj civatalarında belirgin deformasyon, bazılarında
kopma
=== agir (Ağır Hasar) ===
- Taşıyıcı Sistem: Ciddi hasar görmüş, kısmi göçme riski yüksek
- Kolonlar: Çok geniş çatlaklar, beton ezilmesi, donatılarda belirgin burkulma
ve kopma. Bazı kolonlarda tam kesit kaybı
- Kirişler: Çok geniş çatlaklar, orta açıklıklarda aşırı sehim, mesnetlerde
kesme kırılmaları
- Döşemeler: Geniş çatlaklar, yer yer göçme, büyük sehimler
- Perde Duvarlar: Derin diagonal çatlaklar, köşelerde ezilme ve parça
kopmaları
- Merdiven: Kısmi göçme, kullanılamaz durumda
- Balkonlar: Bazılarının tamamen çökmesi, diğerlerinde aşırı sehim ve
çatlaklar
- Duvarlar: Çok geniş çatlaklar, bazı duvarların tamamen yıkılması, kalanların
düzlem dışı stabilitesini kaybetmesi
- Köşe Birleşimleri: Tam ayrılma
- Çatı: Büyük oranda çökme, taşıyıcı sistemin çoğunun göçmesi
- Bacalar: Derin yıkılma, üst veya alt kısımlarda devrilme
- Bağlantı Noktaları: Birçok noktada kopma, kaynaklı birleşimlerde yırtılma
- Cephe Elemanları: Büyük oranda düşme
- Zemin Bağlantıları: Çoğu ankraj civatasında kopma, temel-kolon bağlantısında
ayrılma
=== yikim (Yıkım / Yıkılmak Üzere) ===
- Taşıyıcı Sistem: Tamamen göçmüş veya göçme eşiğinde
- Kolonlar: Çoğu kolonun tam kesit kaybı, düşey taşıma kapasitesinin
yitirilmesi
- Kirişler: Büyük çoğunluğunda kopma veya aşırı deformasyon
- Döşemeler: Geniş alanlarda göçme
- Perde Duvarlar: Tamamen parçalanma veya devrilme
- Merdiven: Tamamen göçme
- Balkonlar: Tamamının çökmesi
- Duvarlar: Büyük çoğunluğunun veya tamamının yıkılması
- Köşe Birleşimleri: Tamamen ayrılma, bağlantı kaybı
- Çatı: Tamamen çökme
- Bacalar: Tamamen yıkılma
- Bağlantı Noktaları: Çoğunda veya tamamında kopma
- Cephe Elemanları: Tamamına yakınının düşmesi
- Zemin Bağlantıları: Tamamına yakınında kopma, yapı stabilitesinin tamamen
kaybı
Kurallar:
- Sosyal medya metinleri günlük dille yazılır; ifadeleri tablodaki karşılığına
çevirerek değerlendir (örneğin "yerle bir oldu", "enkaz" -> yikim; "her an
çökebilir", "kolonları patlamış" -> agir; "demirleri görünüyor", "beton
dökülmüş" -> orta; "kılcal çatlak", "sıva çatladı" -> hafif; "sapasağlam",
"bir şey olmamış" -> hasarsiz).
- Metinde birden fazla eleman farklı seviyede anlatılıyorsa, EN AĞIR hasarlı
elemanın seviyesini ver.
- Kararını sadece metinde açıkça yazana dayandır; niyet okuma yapma, metinde
olmayan hasarı varsayma.
- Kararsız kaldığında en olası tek kodu seç; beş kod dışında hiçbir değer
üretme.
```

**English translation**

```text
You will be given Turkish social media texts that mention the structural
condition of a building after an earthquake. Your task is to assign the damage
level of the building described in each text to one of the 5 levels below.
For each text, use only one of the following five codes (spelled exactly like
this, lowercase, no Turkish characters):
- "hasarsiz" : Undamaged / Negligible
- "hafif"    : Slight Damage
- "orta"     : Moderate Damage
- "agir"     : Heavy Damage
- "yikim"    : Collapse / Imminent Collapse
Determine the levels according to the damage table below. Under each level,
the condition of the building elements at that level is given.
=== hasarsiz (Undamaged / Negligible) ===
- Load-bearing system: No visible damage
- Columns: No cracks or deformation
- Beams: No cracks or deflection
- Slabs: No cracks or deflection
- Shear walls: No damage
- Stairs: No damage
- Balconies: No damage
- Walls: No visible cracks
- Corner connections: No separation
- Roof: No damage
- Chimneys: Very fine cracks may be present
- Connection points: No damage
- Façade elements: No damage
- Base connections: No damage
=== hafif (Slight Damage) ===
- Load-bearing system: Generally sound, remains functional
- Columns: Fine cracks may be present, especially in beam–column joint regions
- Beams: Fine cracks, especially in the support regions, very slight
deflection may be present
- Slabs: Slight cracks
- Shear walls: Fine cracks may be present
- Stairs: Fine cracks may be present
- Balconies: Slight cracks, especially at the connection points
- Walls: Fine cracks, especially at window and door edges
- Corner connections: Very slight separations may be present
- Roof: Slight displacement of tiles, small cracks in timber elements
- Chimneys: Clearly visible cracks, small pieces falling
- Connection points: Very slight loosening of the bolts may be present
- Façade elements: Slight cracks and separations
- Base connections: Slight loosening of the anchor bolt may be present
=== orta (Moderate Damage) ===
- Load-bearing system: Damaged but still standing, requires repair
- Columns: Clearly visible cracks, especially at the lower and upper ends.
Concrete spalling and rebar exposure in some columns. Buckling in some columns
(especially in the lower stories)
- Beams: Wide cracks, especially in the support regions. Concrete spalling in
regions without closely spaced stirrups, pronounced deflection
- Slabs: Clearly visible cracks, small deflections
- Shear walls: Diagonal cracks, crushing at the corners
- Stairs: Clearly visible cracks, fractures in the steps
- Balconies: Wide cracks, pronounced deflection in the cantilevers
- Walls: Wide cracks, diagonal cracks, out-of-plane deformations
- Corner connections: Pronounced separations
- Roof: Partial collapse, fractures in the elements, displacement of most of
the roof covering
- Chimneys: Partial collapse, overturning of the upper parts
- Connection points: Rupture of some bolts, cracks in welded connections
- Façade elements: Partial falling, separations at the connection points
- Base connections: Pronounced deformation of the anchor bolts, rupture of
some
=== agir (Heavy Damage) ===
- Load-bearing system: Severely damaged, high risk of partial collapse
- Columns: Very wide cracks, concrete crushing, pronounced rebar buckling and
rupture. Complete section loss in some columns
- Beams: Very wide cracks, excessive deflection at midspan, shear failures at
the supports
- Slabs: Wide cracks, collapse in places, large deflections
- Shear walls: Deep diagonal cracks, crushing and pieces breaking off at the
corners
- Stairs: Partial collapse, unusable
- Balconies: Complete collapse of some, excessive deflection and cracks in the
others
- Walls: Very wide cracks, complete collapse of some walls, loss of
out-of-plane stability in the remaining ones
- Corner connections: Full separation
- Roof: Extensive collapse, collapse of most of the load-bearing system
- Chimneys: Severe collapse, overturning of the upper or lower parts
- Connection points: Rupture at many points, tearing in welded connections
- Façade elements: Falling of a large portion
- Base connections: Rupture of most anchor bolts, separation at the
foundation–column connection
=== yikim (Collapse / Imminent Collapse) ===
- Load-bearing system: Completely collapsed or on the verge of collapse
- Columns: Complete section loss in most columns, loss of vertical
load-carrying capacity
- Beams: Rupture or excessive deformation in the great majority
- Slabs: Collapse over large areas
- Shear walls: Complete disintegration or overturning
- Stairs: Complete collapse
- Balconies: Collapse of all
- Walls: Collapse of the great majority or all
- Corner connections: Complete separation, loss of connection
- Roof: Complete collapse
- Chimneys: Complete collapse
- Connection points: Rupture of most or all
- Façade elements: Falling of nearly all
- Base connections: Rupture of nearly all, complete loss of structural
stability
Rules:
- Social media texts are written in everyday language; evaluate the
expressions by converting them to their equivalents in the table (for example,
"yerle bir oldu" [razed to the ground], "enkaz" [rubble] -> yikim; "her an
çökebilir" [could collapse at any moment], "kolonları patlamış" [its columns
have burst] -> agir; "demirleri görünüyor" [its rebars are visible], "beton
dökülmüş" [the concrete has spalled] -> orta; "kılcal çatlak" [hairline
crack], "sıva çatladı" [the plaster cracked] -> hafif; "sapasağlam" [perfectly
sound], "bir şey olmamış" [nothing happened to it] -> hasarsiz).
- If more than one element is described at different levels in the text, give
the level of the MOST HEAVILY damaged element.
- Base your decision only on what is explicitly written in the text; do not
infer intent, and do not assume damage that is not in the text.
- When undecided, choose the single most likely code; do not produce any value
other than the five codes.
```
