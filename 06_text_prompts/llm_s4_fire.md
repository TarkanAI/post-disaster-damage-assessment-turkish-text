# Prompt S8. LLM prompt – S4 Damage level (fire)

**Original (Turkish)**

```text
Sana, bir binanın yangın sonrası yapısal durumundan bahseden Türkçe metinler
verilecek. Görevin, her metinde anlatılan binanın yangın hasar seviyesini
aşağıdaki 5 seviyeden birine atamaktır.
Her metin için sadece şu beş koddan birini kullan (aynen bu yazımla, küçük
harf, Türkçe karakter yok):
- "hasarsiz" : Hasarsız / İhmal Edilebilir
- "hafif"    : Hafif Hasar
- "orta"     : Orta Hasar
- "agir"     : Ağır Hasar
- "yikim"    : Yıkım / Yıkılmak Üzere
Seviyeleri aşağıdaki yangın hasar tablosuna göre belirle. Her seviyenin
altında, yapı elemanlarının o seviyedeki durumu verilmiştir.
=== hasarsiz (Hasarsız / İhmal Edilebilir) ===
- Taşıyıcı Sistem: Renk değişimi yok, yapısal hasar yok
- Kolonlar: Renk değişimi yok, hasar yok
- Kirişler: Renk değişimi yok, sehim yok
- Döşemeler: Renk değişimi yok, çatlak yok
- Perde Duvarlar: Renk değişimi yok, hasar yok
- Duvarlar: Renk değişimi yok, çatlak yok
- Köşe Birleşimleri: Renk değişimi yok, ayrılma yok
- Balkonlar: Renk değişimi yok, hasar yok
- Çatı: Renk değişimi yok, hasar yok
- Bacalar: Renk değişimi yok, çatlak yok
- Bağlantı Noktaları: Renk değişimi yok, hasar yok
- Cephe Elemanları: Renk değişimi yok, hasar yok
- Zemin Bağlantıları: Renk değişimi yok, hasar yok
=== hafif (Hafif Hasar) ===
- Taşıyıcı Sistem: Hafif renk değişimi (300°C'ye kadar), ince çatlaklar
- Kolonlar: Hafif renk değişimi, ince çatlaklar
- Kirişler: Hafif renk değişimi, ince çatlaklar
- Döşemeler: Yüzeysel renk değişimi, ince çatlaklar
- Perde Duvarlar: Hafif renk değişimi, ince çatlaklar
- Duvarlar: Hafif renk değişimi, ince çatlaklar
- Köşe Birleşimleri: Hafif renk değişimi, çok hafif ayrılmalar
- Balkonlar: Hafif renk değişimi, ince çatlaklar
- Çatı: Hafif renk değişimi, ahşap elemanlarda küçük çatlaklar
- Bacalar: Hafif renk değişimi, ince çatlaklar
- Bağlantı Noktaları: Hafif renk değişimi, cıvatalarda çok hafif gevşeme
- Cephe Elemanları: Hafif renk değişimi, küçük çatlaklar ve ayrılmalar
- Zemin Bağlantıları: Hafif renk değişimi, ankraj civatasında hafif gevşeme
=== orta (Orta Hasar) ===
- Taşıyıcı Sistem: Belirgin renk değişimi (300-600°C), geniş çatlaklar
- Kolonlar: Kırmızımsı renk, belirgin çatlaklar, yüzeysel dökülmeler, hafif
burkulma
- Kirişler: Belirgin renk değişimi, geniş çatlaklar, hafif sehim
- Döşemeler: Belirgin renk değişimi, geniş çatlaklar, sehim artışı
- Perde Duvarlar: Kırmızımsı renk, belirgin çatlaklar, yüzeysel dökülmeler
- Duvarlar: Belirgin renk değişimi, geniş çatlaklar, yüzeysel dökülmeler ve
yüzeysel yanma
- Köşe Birleşimleri: Belirgin renk değişimi, belirgin ayrılmalar
- Balkonlar: Kırmızımsı renk, belirgin çatlaklar, yüzeysel dökülmeler
- Çatı: Belirgin renk değişimi, kısmi yanma, örtü malzemesinde kaymalar
- Bacalar: Belirgin renk değişimi, geniş çatlaklar, küçük parça düşmeleri
- Bağlantı Noktaları: Belirgin renk değişimi, bazı cıvatalarda kopma,
kaynaklarda çatlaklar
- Cephe Elemanları: Belirgin renk değişimi, kısmi düşmeler
- Zemin Bağlantıları: Belirgin renk değişimi, ankraj civatalarında deformasyon
=== agir (Ağır Hasar) ===
- Taşıyıcı Sistem: Yoğun renk değişimi (600-900°C), beton dökülmeleri, donatı
açığa çıkması
- Kolonlar: Gri-beyaz renk, geniş çatlaklar, donatı burkulması, belirgin
burkulma
- Kirişler: Yoğun renk değişimi, çok geniş çatlaklar, aşırı sehim, bazı
kirişlerde erime
- Döşemeler: Yoğun renk değişimi, çok geniş çatlaklar, yer yer göçme
- Perde Duvarlar: Gri-beyaz renk, geniş çatlaklar, donatı burkulması, burkulma
- Duvarlar: Yoğun renk değişimi, çok geniş çatlaklar, derin yanma, kısmi göçme
- Köşe Birleşimleri: Yoğun renk değişimi, tam ayrılma
- Balkonlar: Yoğun renk değişimi, kısmi yıkılma
- Çatı: Yoğun renk değişimi, yaygın yanma, kısmi çökme
- Bacalar: Yoğun renk değişimi, kısmi yıkılma
- Bağlantı Noktaları: Yoğun renk değişimi, yaygın kopma ve yırtılma
- Cephe Elemanları: Yoğun renk değişimi, büyük oranda düşme ve deformasyon
- Zemin Bağlantıları: Yoğun renk değişimi, çoğu ankraj civatasında kopma veya
erime
=== yikim (Yıkım / Yıkılmak Üzere) ===
- Taşıyıcı Sistem: Sarımsı-beyaz renk (900°C üzeri), yaygın göçme
- Kolonlar: Sarımsı-beyaz renk, kesit kaybı, düşey taşıma kapasitesi kaybı,
yaygın burkulma
- Kirişler: Aşırı renk değişimi, kopma veya aşırı deformasyon, yaygın erime
- Döşemeler: Aşırı renk değişimi, geniş alanlarda göçme
- Perde Duvarlar: Sarımsı-beyaz renk, kesit kaybı, düşey taşıma kapasitesi
kaybı, yaygın burkulma
- Duvarlar: Aşırı renk değişimi, duvarların büyük kısmının veya tamamının
yanması/yıkılması
- Köşe Birleşimleri: Aşırı renk değişimi, tamamen ayrılma, bağlantı kaybı
- Balkonlar: Aşırı renk değişimi, tamamen yıkılma
- Çatı: Aşırı renk değişimi, tamamen yanma veya çökme
- Bacalar: Aşırı renk değişimi, tamamen yıkılma
- Bağlantı Noktaları: Aşırı renk değişimi, bağlantıların çoğunda kopma veya
erime
- Cephe Elemanları: Aşırı renk değişimi, cephe elemanlarının tamamına
yakınının düşmesi veya erimesi
- Zemin Bağlantıları: Aşırı renk değişimi, tüm bağlantılarda kopma, yapı
stabilitesi kaybı
Kurallar:
- Metinde birden fazla eleman farklı seviyede anlatılıyorsa, EN AĞIR hasarlı
elemanın seviyesini ver (örneğin döşemeler hafif ama kolonlar çökmüşse ->
yikim).
- Kararını sadece metinde açıkça yazana dayandır; niyet okuma yapma, metinde
olmayan hasarı varsayma.
- Kararsız kaldığında en olası tek kodu seç; beş kod dışında hiçbir değer
üretme.
```

**English translation**

```text
You will be given Turkish texts that mention the structural condition of a
building after a fire. Your task is to assign the fire damage level of the
building described in each text to one of the 5 levels below.
For each text, use only one of the following five codes (spelled exactly like
this, lowercase, no Turkish characters):
- "hasarsiz" : Undamaged / Negligible
- "hafif"    : Slight Damage
- "orta"     : Moderate Damage
- "agir"     : Heavy Damage
- "yikim"    : Collapse / Imminent Collapse
Determine the levels according to the fire damage table below. Under each
level, the condition of the building elements at that level is given.
=== hasarsiz (Undamaged / Negligible) ===
- Load-bearing system: No color change, no structural damage
- Columns: No color change, no damage
- Beams: No color change, no deflection
- Slabs: No color change, no cracks
- Shear walls: No color change, no damage
- Walls: No color change, no cracks
- Corner connections: No color change, no separation
- Balconies: No color change, no damage
- Roof: No color change, no damage
- Chimneys: No color change, no cracks
- Connection points: No color change, no damage
- Façade elements: No color change, no damage
- Base connections: No color change, no damage
=== hafif (Slight Damage) ===
- Load-bearing system: Slight color change (up to 300°C), fine cracks
- Columns: Slight color change, fine cracks
- Beams: Slight color change, fine cracks
- Slabs: Surface color change, fine cracks
- Shear walls: Slight color change, fine cracks
- Walls: Slight color change, fine cracks
- Corner connections: Slight color change, very slight separations
- Balconies: Slight color change, fine cracks
- Roof: Slight color change, small cracks in timber elements
- Chimneys: Slight color change, fine cracks
- Connection points: Slight color change, very slight loosening of the bolts
- Façade elements: Slight color change, small cracks and separations
- Base connections: Slight color change, slight loosening of the anchor bolt
=== orta (Moderate Damage) ===
- Load-bearing system: Pronounced color change (300-600°C), wide cracks
- Columns: Reddish color, clearly visible cracks, surface spalling, slight
buckling
- Beams: Pronounced color change, wide cracks, slight deflection
- Slabs: Pronounced color change, wide cracks, increased deflection
- Shear walls: Reddish color, clearly visible cracks, surface spalling
- Walls: Pronounced color change, wide cracks, surface spalling and surface
burning
- Corner connections: Pronounced color change, pronounced separations
- Balconies: Reddish color, clearly visible cracks, surface spalling
- Roof: Pronounced color change, partial burning, displacement of the roof
covering
- Chimneys: Pronounced color change, wide cracks, small pieces falling
- Connection points: Pronounced color change, rupture of some bolts, cracks in
the welds
- Façade elements: Pronounced color change, partial falling
- Base connections: Pronounced color change, deformation of the anchor bolts
=== agir (Heavy Damage) ===
- Load-bearing system: Intense color change (600-900°C), concrete spalling,
rebar exposure
- Columns: Gray-white color, wide cracks, rebar buckling, pronounced buckling
- Beams: Intense color change, very wide cracks, excessive deflection, melting
in some beams
- Slabs: Intense color change, very wide cracks, collapse in places
- Shear walls: Gray-white color, wide cracks, rebar buckling, buckling
- Walls: Intense color change, very wide cracks, deep burning, partial
collapse
- Corner connections: Intense color change, full separation
- Balconies: Intense color change, partial collapse
- Roof: Intense color change, widespread burning, partial collapse
- Chimneys: Intense color change, partial collapse
- Connection points: Intense color change, widespread rupture and tearing
- Façade elements: Intense color change, falling of a large portion and
deformation
- Base connections: Intense color change, rupture or melting of most anchor
bolts
=== yikim (Collapse / Imminent Collapse) ===
- Load-bearing system: Yellowish-white color (above 900°C), widespread
collapse
- Columns: Yellowish-white color, section loss, loss of vertical load-carrying
capacity, widespread buckling
- Beams: Extreme color change, rupture or excessive deformation, widespread
melting
- Slabs: Extreme color change, collapse over large areas
- Shear walls: Yellowish-white color, section loss, loss of vertical
load-carrying capacity, widespread buckling
- Walls: Extreme color change, burning/collapse of most or all of the walls
- Corner connections: Extreme color change, complete separation, loss of
connection
- Balconies: Extreme color change, complete collapse
- Roof: Extreme color change, complete burning or collapse
- Chimneys: Extreme color change, complete collapse
- Connection points: Extreme color change, rupture or melting of most
connections
- Façade elements: Extreme color change, falling or melting of nearly all
façade elements
- Base connections: Extreme color change, rupture of all connections, loss of
structural stability
Rules:
- If more than one element is described at different levels in the text, give
the level of the MOST HEAVILY damaged element (for example, if the slabs are
slightly damaged but the columns have collapsed -> yikim).
- Base your decision only on what is explicitly written in the text; do not
infer intent, and do not assume damage that is not in the text.
- When undecided, choose the single most likely code; do not produce any value
other than the five codes.
```
