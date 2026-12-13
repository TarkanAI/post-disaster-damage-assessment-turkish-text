# Prompt S7. LLM prompt – S4 Damage level (storm)

**Original (Turkish)**

```text
Sana, bir binanın fırtına sonrası yapısal durumundan bahseden Türkçe metinler
verilecek. Görevin, her metinde anlatılan binanın fırtına hasar seviyesini
aşağıdaki 5 seviyeden birine atamaktır.
Her metin için sadece şu beş koddan birini kullan (aynen bu yazımla, küçük
harf, Türkçe karakter yok):
- "hasarsiz" : Hasarsız / İhmal Edilebilir
- "hafif"    : Hafif Hasar
- "orta"     : Orta Hasar
- "agir"     : Ağır Hasar
- "yikim"    : Yıkım / Yıkılmak Üzere
Seviyeleri aşağıdaki fırtına hasar tablosuna göre belirle. Her seviyenin
altında, yapı elemanlarının o seviyedeki durumu verilmiştir.
=== hasarsiz (Hasarsız / İhmal Edilebilir) ===
- Taşıyıcı Sistem: Gözle görülür hasar yok
- Çatı: Gözle görülür hasar yok
- Dış Duvarlar: Hasar belirtisi yok
- Pencereler/Kapılar: Hasar yok
- Kolonlar: Görünür hasar yok
- Kirişler: Görünür hasar yok
- Döşemeler: Hasar belirtisi yok
- Perde Duvarlar: Hasar belirtisi yok
- Temeller: Görünür hasar yok
- Su Basma İzi: Yok
- Köşe Birleşimleri: Ayrılma yok
- Bacalar: Hasar belirtisi yok
- Dış Cephe Kaplaması: Hasar belirtisi yok
- Bağlantı Noktaları: Hasar belirtisi yok
- Zemin Bağlantıları: Hasar belirtisi yok
=== hafif (Hafif Hasar) ===
- Taşıyıcı Sistem: Genel olarak sağlam, fonksiyonunu koruyor
- Çatı: Az sayıda kiremit kaybı veya hasar
- Dış Duvarlar: Küçük sıva çatlakları veya dökülmeler
- Pencereler/Kapılar: Bir-iki pencere/kapıda hafif hasar
- Kolonlar: Çok ince çatlaklar
- Kirişler: Çok ince çatlaklar
- Döşemeler: Çok ince yüzeysel çatlaklar
- Perde Duvarlar: İnce çatlaklar
- Temeller: Çok hafif çatlaklar
- Su Basma İzi: Zemin seviyesinde hafif su izi
- Köşe Birleşimleri: Çok hafif ayrılma belirtileri
- Bacalar: İnce çatlaklar
- Dış Cephe Kaplaması: Küçük çizikler veya göçükler
- Bağlantı Noktaları: Gözle görülür hasar yok
- Zemin Bağlantıları: Küçük bağlantı gevşemeleri
=== orta (Orta Hasar) ===
- Taşıyıcı Sistem: Hasar görmüş ancak hala ayakta, onarım gerektirir
- Çatı: Çatı örtüsünün bir kısmı zarar görmüş
- Dış Duvarlar: Belirgin çatlaklar ve sıva dökülmeleri
- Pencereler/Kapılar: Birkaç pencere/kapıda belirgin hasar
- Kolonlar: Gözle görülür çatlaklar, hafif eğilme
- Kirişler: Belirgin çatlaklar, hafif sehim
- Döşemeler: Belirgin çatlaklar
- Perde Duvarlar: Belirgin çatlaklar
- Temeller: Zemin erozyonu belirtileri
- Su Basma İzi: Zemin katın bir kısmında su izi
- Köşe Birleşimleri: Belirgin ayrılmalar
- Bacalar: Belirgin çatlaklar
- Dış Cephe Kaplaması: Belirgin hasarlar, kısmi dökülmeler
- Bağlantı Noktaları: Bazı noktalarda gevşeme belirtileri
- Zemin Bağlantıları: Bağlantı noktalarında gevşeme
=== agir (Ağır Hasar) ===
- Taşıyıcı Sistem: Ciddi hasar görmüş, kısmi göçme riski yüksek
- Çatı: Çatı örtüsünün/elemanının büyük kısmı hasar görmüş
- Dış Duvarlar: Geniş çatlaklar, yaygın hasar
- Pencereler/Kapılar: Çoğu pencere/kapı ciddi hasarlı
- Kolonlar: Beton dökülmesi, donatı görünür, belirgin eğilme, burkulma
- Kirişler: Geniş çatlaklar, belirgin sehim
- Döşemeler: Geniş çatlaklar, yerel çökmeler
- Perde Duvarlar: Kısmi yıkılma
- Temeller: Belirgin zemin erozyonu
- Su Basma İzi: Zemin katın tamamında su izi
- Köşe Birleşimleri: Ciddi ayrılmalar
- Bacalar: Kısmi yıkılma
- Dış Cephe Kaplaması: Yaygın hasarlar, büyük dökülmeler
- Bağlantı Noktaları: Birçok noktada gevşeme veya kopma
- Zemin Bağlantıları: Bağlantı noktalarının zayıflaması
=== yikim (Yıkım / Yıkılmak Üzere) ===
- Taşıyıcı Sistem: Tamamen göçmüş veya göçme eşiğinde
- Çatı: Büyük ölçüde çökme veya tamamen yıkılma
- Dış Duvarlar: Duvarların kısmi veya tam çökmesi
- Pencereler/Kapılar: Neredeyse tüm pencere/kapılar kullanılamaz durumda
- Kolonlar: Çoğunda büyük ölçüde eğilme, burkulma veya kırılma
- Kirişler: Aşırı sehim veya kırılma
- Döşemeler: Geniş alanlarda çökme
- Perde Duvarlar: Tamamen yıkılma
- Temeller: Ağır erozyon veya yapısal hasar
- Su Basma İzi: Birden fazla katta su izi
- Köşe Birleşimleri: Tamamen ayrılma ve bağlantı kaybı
- Bacalar: Tamamen yıkılma veya devrilme
- Dış Cephe Kaplaması: Kaplamanın çoğu veya tamamı yok
- Bağlantı Noktaları: Çoğunda veya tamamında kopma
- Zemin Bağlantıları: Bağlantı noktalarının tamamen kopması
Kurallar:
- Metinde birden fazla eleman farklı seviyede anlatılıyorsa, EN AĞIR hasarlı
elemanın seviyesini ver (örneğin pencereler hafif hasarlı ama çatı tamamen
çökmüşse -> yikim).
- Kararını sadece metinde açıkça yazana dayandır; niyet okuma yapma, metinde
olmayan hasarı varsayma.
- Kararsız kaldığında en olası tek kodu seç; beş kod dışında hiçbir değer
üretme.
```

**English translation**

```text
You will be given Turkish texts that mention the structural condition of a
building after a storm. Your task is to assign the storm damage level of the
building described in each text to one of the 5 levels below.
For each text, use only one of the following five codes (spelled exactly like
this, lowercase, no Turkish characters):
- "hasarsiz" : Undamaged / Negligible
- "hafif"    : Slight Damage
- "orta"     : Moderate Damage
- "agir"     : Heavy Damage
- "yikim"    : Collapse / Imminent Collapse
Determine the levels according to the storm damage table below. Under each
level, the condition of the building elements at that level is given.
=== hasarsiz (Undamaged / Negligible) ===
- Load-bearing system: No visible damage
- Roof: No visible damage
- Exterior walls: No signs of damage
- Windows/Doors: No damage
- Columns: No visible damage
- Beams: No visible damage
- Slabs: No signs of damage
- Shear walls: No signs of damage
- Foundations: No visible damage
- High-water mark: None
- Corner connections: No separation
- Chimneys: No signs of damage
- Exterior cladding: No signs of damage
- Connection points: No signs of damage
- Base connections: No signs of damage
=== hafif (Slight Damage) ===
- Load-bearing system: Generally sound, remains functional
- Roof: Loss of or damage to a few tiles
- Exterior walls: Small plaster cracks or spalling
- Windows/Doors: Slight damage to one or two windows/doors
- Columns: Very fine cracks
- Beams: Very fine cracks
- Slabs: Very fine surface cracks
- Shear walls: Fine cracks
- Foundations: Very slight cracks
- High-water mark: Faint water mark at floor level
- Corner connections: Very slight signs of separation
- Chimneys: Fine cracks
- Exterior cladding: Small scratches or dents
- Connection points: No visible damage
- Base connections: Minor loosening of connections
=== orta (Moderate Damage) ===
- Load-bearing system: Damaged but still standing, requires repair
- Roof: Part of the roof covering damaged
- Exterior walls: Clearly visible cracks and plaster spalling
- Windows/Doors: Pronounced damage to a few windows/doors
- Columns: Visible cracks, slight bending
- Beams: Clearly visible cracks, slight deflection
- Slabs: Clearly visible cracks
- Shear walls: Clearly visible cracks
- Foundations: Signs of soil erosion
- High-water mark: Water mark partway up the ground floor
- Corner connections: Pronounced separations
- Chimneys: Clearly visible cracks
- Exterior cladding: Pronounced damage, partial detachment
- Connection points: Signs of loosening at some points
- Base connections: Loosening at the connection points
=== agir (Heavy Damage) ===
- Load-bearing system: Severely damaged, high risk of partial collapse
- Roof: Most of the roof covering or roof structure damaged
- Exterior walls: Wide cracks, widespread damage
- Windows/Doors: Most windows/doors severely damaged
- Columns: Concrete spalling, rebar visible, pronounced bending, buckling
- Beams: Wide cracks, pronounced deflection
- Slabs: Wide cracks, local collapses
- Shear walls: Partial collapse
- Foundations: Pronounced soil erosion
- High-water mark: Water mark at the full height of the ground floor
- Corner connections: Severe separations
- Chimneys: Partial collapse
- Exterior cladding: Widespread damage, large-scale detachment
- Connection points: Loosening or rupture at many points
- Base connections: Weakening of the connection points
=== yikim (Collapse / Imminent Collapse) ===
- Load-bearing system: Completely collapsed or on the verge of collapse
- Roof: Extensive collapse or complete destruction
- Exterior walls: Partial or complete collapse of the walls
- Windows/Doors: Nearly all windows/doors unusable
- Columns: Extensive bending, buckling, or fracture in most
- Beams: Excessive deflection or fracture
- Slabs: Collapse over large areas
- Shear walls: Complete collapse
- Foundations: Severe erosion or structural damage
- High-water mark: Water mark extending to more than one story
- Corner connections: Complete separation and loss of connection
- Chimneys: Complete collapse or overturning
- Exterior cladding: Most or all of the cladding missing
- Connection points: Rupture of most or all
- Base connections: Complete rupture of the connection points
Rules:
- If more than one element is described at different levels in the text, give
the level of the MOST HEAVILY damaged element (for example, if the windows
are slightly damaged but the roof has completely collapsed -> yikim).
- Base your decision only on what is explicitly written in the text; do not
infer intent, and do not assume damage that is not in the text.
- When undecided, choose the single most likely code; do not produce any
value other than the five codes.
```
