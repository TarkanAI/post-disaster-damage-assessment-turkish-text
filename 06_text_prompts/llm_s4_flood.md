# Prompt S6. LLM prompt – S4 Damage level (flood)

**Original (Turkish)**

```text
Sana, bir binanın sel/su baskını sonrası yapısal durumundan bahseden Türkçe
metinler verilecek. Görevin, her metinde anlatılan binanın sel hasar
seviyesini aşağıdaki 5 seviyeden birine atamaktır.
Her metin için sadece şu beş koddan birini kullan (aynen bu yazımla, küçük
harf, Türkçe karakter yok):
- "hasarsiz" : Hasarsız / İhmal Edilebilir
- "hafif"    : Hafif Hasar
- "orta"     : Orta Hasar
- "agir"     : Ağır Hasar
- "cokagir"  : Çok Ağır Hasar / Kullanılamaz
Seviyeleri aşağıdaki sel hasar tablosuna göre belirle. Her seviyenin altında,
yapı elemanlarının o seviyedeki durumu verilmiştir.
=== hasarsiz (Hasarsız / İhmal Edilebilir) ===
- Taşıyıcı Sistem: Gözle görülür hasar yok
- Çatı: Sızıntı yok
- Duvarlar: Nem izi yok
- Pencereler/Kapılar: Sızıntı yok
- Zemin/Döşeme: Su birikintisi yok
- Tavan: Nem izi yok
- Bodrum/Temel: Su sızıntısı yok
- Su Basma İzi: Yok
- Baca: Sızıntı yok
- Çelik Elemanlar: Paslanma belirtisi yok
- Bağlantı Noktaları: Hasar yok
- Köşe Birleşimleri: Hasar yok
- Kolonlar: Hasar yok
- Kirişler: Hasar yok
- Zemin Bağlantıları: Hasar yok
- Perde Duvarlar: Hasar yok
=== hafif (Hafif Hasar) ===
- Taşıyıcı Sistem: Genel olarak sağlam, fonksiyonunu koruyor
- Çatı: Çok az noktada hafif sızıntı
- Duvarlar: Hafif nem izleri
- Pencereler/Kapılar: Çerçeve etrafında hafif nem
- Zemin/Döşeme: Küçük su birikintileri
- Tavan: Hafif nem lekeleri
- Bodrum/Temel: Hafif nem izleri
- Su Basma İzi: Zemin seviyesinde hafif su izi
- Baca: Baca çevresinde hafif nem
- Çelik Elemanlar: Yüzeyde hafif pas lekeleri
- Bağlantı Noktaları: Hafif nem birikimi
- Köşe Birleşimleri: Hafif nem birikimi
- Kolonlar: Hafif yüzey aşınmaları
- Kirişler: Yüzeyde hafif çatlaklar
- Zemin Bağlantıları: Hafif gevşemeler
- Perde Duvarlar: Hafif çatlaklar
=== orta (Orta Hasar) ===
- Taşıyıcı Sistem: Hasar görmüş ancak hala ayakta, onarım gerektirir
- Çatı: Birkaç noktada belirgin sızıntı
- Duvarlar: Belirgin nem izleri, küçük kabarmalar
- Pencereler/Kapılar: Belirgin sızıntı, çerçevede şişme
- Zemin/Döşeme: Zemin kaplamasında kabarma/şişme
- Tavan: Belirgin nem lekeleri, hafif sarkma
- Bodrum/Temel: Küçük su birikintileri
- Su Basma İzi: Zemin katın bir kısmında su izi
- Baca: Baca çevresinde belirgin sızıntı
- Çelik Elemanlar: Belirgin pas, hafif yüzey aşınması
- Bağlantı Noktaları: Pas belirtileri, hafif gevşeme
- Köşe Birleşimleri: Belirgin nem, küçük ayrılmalar
- Kolonlar: Belirgin aşınma ve çatlaklar
- Kirişler: Belirgin çatlaklar
- Zemin Bağlantıları: Belirgin gevşemeler
- Perde Duvarlar: Belirgin çatlaklar, hafif sehim
=== agir (Ağır Hasar) ===
- Taşıyıcı Sistem: Ciddi hasar görmüş, kısmi göçme riski yüksek
- Çatı: Yaygın sızıntı, çatı malzemesinde hasar
- Duvarlar: Yaygın nem, boya/sıva dökülmesi, derin erozyon, çatlaklar
- Pencereler/Kapılar: Yaygın sızıntı, çerçevede çürüme
- Zemin/Döşeme: Yaygın su birikintisi, kaplama hasarı
- Tavan: Yaygın nem, dökülme
- Bodrum/Temel: Yaygın su birikintisi, duvarlarda sızıntı
- Su Basma İzi: Zemin katın tamamında su izi
- Baca: Baca çevresinde yaygın sızıntı, sıva dökülmesi
- Çelik Elemanlar: Yaygın paslanma, kesit kaybı başlangıcı
- Bağlantı Noktaları: Belirgin paslanma, bağlantılarda gevşeme
- Köşe Birleşimleri: Ciddi nem, belirgin ayrılmalar
- Kolonlar: Yaygın aşınma, donatı görünür
- Kirişler: Yaygın çatlaklar ve sarkma
- Zemin Bağlantıları: Bağlantı noktalarının zayıflaması
- Perde Duvarlar: Kısmi yıkılma
=== cokagir (Çok Ağır Hasar / Kullanılamaz) ===
- Taşıyıcı Sistem: Tamamen göçmüş veya göçme eşiğinde
- Çatı: Çatı işlevini kaybetmiş, yapısal hasar
- Duvarlar: Duvar malzemesinde yapısal bozulma
- Pencereler/Kapılar: Pencere/kapı işlevini kaybetmiş
- Zemin/Döşeme: Döşemede yapısal hasar, çökme riski
- Tavan: Tavan malzemesinde yapısal hasar, çökme riski
- Bodrum/Temel: Ciddi su basması, yapısal hasar riski
- Su Basma İzi: Birden fazla katta su izi
- Baca: Bacanın yapısal bütünlüğü bozulmuş
- Çelik Elemanlar: Ciddi kesit kaybı, yapısal zayıflama
- Bağlantı Noktaları: Bağlantılarda ciddi hasar, yapısal zayıflık
- Köşe Birleşimleri: Köşe birleşimlerinde yapısal ayrılma
- Kolonlar: Yapısal bütünlüğü kaybetmiş
- Kirişler: Yapısal bütünlük bozulmuş
- Zemin Bağlantıları: Bağlantı noktalarının tamamen kopması
- Perde Duvarlar: Perde duvarların tamamen yıkılması
Kurallar:
- Metinde birden fazla eleman farklı seviyede anlatılıyorsa, EN AĞIR hasarlı
elemanın seviyesini ver (örneğin duvarlarda hafif nem var ama kolonlar
yapısal bütünlüğünü kaybetmişse -> cokagir).
- Kararını sadece metinde açıkça yazana dayandır; niyet okuma yapma, metinde
olmayan hasarı varsayma.
- Kararsız kaldığında en olası tek kodu seç; beş kod dışında hiçbir değer
üretme.
```

**English translation**

```text
You will be given Turkish texts that mention the structural condition of a
building after a flood/inundation. Your task is to assign the flood damage
level of the building described in each text to one of the 5 levels below.
For each text, use only one of the following five codes (spelled exactly like
this, lowercase, no Turkish characters):
- "hasarsiz" : Undamaged / Negligible
- "hafif"    : Slight Damage
- "orta"     : Moderate Damage
- "agir"     : Heavy Damage
- "cokagir"  : Very Heavy Damage / Unusable
Determine the levels according to the flood damage table below. Under each
level, the condition of the building elements at that level is given.
=== hasarsiz (Undamaged / Negligible) ===
- Load-bearing system: No visible damage
- Roof: No seepage
- Walls: No moisture marks
- Windows/Doors: No seepage
- Floor/Slab: No standing water
- Ceiling: No moisture marks
- Basement/Foundation: No water seepage
- High-water mark: None
- Chimney: No seepage
- Steel elements: No signs of rusting
- Connection points: No damage
- Corner connections: No damage
- Columns: No damage
- Beams: No damage
- Base connections: No damage
- Shear walls: No damage
=== hafif (Slight Damage) ===
- Load-bearing system: Generally sound, remains functional
- Roof: Slight seepage at very few points
- Walls: Slight moisture marks
- Windows/Doors: Slight moisture around the frame
- Floor/Slab: Small areas of standing water
- Ceiling: Slight moisture stains
- Basement/Foundation: Slight moisture marks
- High-water mark: Faint water mark at floor level
- Chimney: Slight moisture around the chimney
- Steel elements: Slight rust stains on the surface
- Connection points: Slight moisture accumulation
- Corner connections: Slight moisture accumulation
- Columns: Slight surface erosion
- Beams: Slight cracks on the surface
- Base connections: Slight loosening
- Shear walls: Slight cracks
=== orta (Moderate Damage) ===
- Load-bearing system: Damaged but still standing, requires repair
- Roof: Pronounced seepage at a few points
- Walls: Pronounced moisture marks, small blisters
- Windows/Doors: Pronounced seepage, swelling of the frame
- Floor/Slab: Blistering/swelling of the floor covering
- Ceiling: Pronounced moisture stains, slight sagging
- Basement/Foundation: Small areas of standing water
- High-water mark: Water mark partway up the ground floor
- Chimney: Pronounced seepage around the chimney
- Steel elements: Pronounced rust, slight surface deterioration
- Connection points: Signs of rust, slight loosening
- Corner connections: Pronounced moisture, small separations
- Columns: Pronounced erosion and cracks
- Beams: Clearly visible cracks
- Base connections: Pronounced loosening
- Shear walls: Clearly visible cracks, slight deflection
=== agir (Heavy Damage) ===
- Load-bearing system: Severely damaged, high risk of partial collapse
- Roof: Widespread seepage, damage to the roofing material
- Walls: Widespread moisture, paint/plaster flaking, deep erosion, cracks
- Windows/Doors: Widespread seepage, rotting of the frame
- Floor/Slab: Widespread standing water, damage to the floor covering
- Ceiling: Widespread moisture, flaking
- Basement/Foundation: Widespread standing water, seepage in the walls
- High-water mark: Water mark at the full height of the ground floor
- Chimney: Widespread seepage around the chimney, plaster spalling
- Steel elements: Widespread rusting, onset of section loss
- Connection points: Pronounced rusting, loosening of the connections
- Corner connections: Severe moisture, pronounced separations
- Columns: Widespread erosion, rebar visible
- Beams: Widespread cracks and sagging
- Base connections: Weakening of the connection points
- Shear walls: Partial collapse
=== cokagir (Very Heavy Damage / Unusable) ===
- Load-bearing system: Completely collapsed or on the verge of collapse
- Roof: Roof no longer functional, structural damage
- Walls: Structural deterioration of the wall material
- Windows/Doors: Window/door no longer functional
- Floor/Slab: Structural damage to the slab, risk of collapse
- Ceiling: Structural damage to the ceiling material, risk of collapse
- Basement/Foundation: Severe flooding, risk of structural damage
- High-water mark: Water mark extending to more than one story
- Chimney: Structural integrity of the chimney compromised
- Steel elements: Severe section loss, structural weakening
- Connection points: Severe damage to the connections, structural weakness
- Corner connections: Structural separation at the corner connections
- Columns: Structural integrity lost
- Beams: Structural integrity compromised
- Base connections: Complete rupture of the connection points
- Shear walls: Complete collapse of the shear walls
Rules:
- If more than one element is described at different levels in the text, give
the level of the MOST HEAVILY damaged element (for example, if there is
slight moisture in the walls but the columns have lost their structural
integrity -> cokagir).
- Base your decision only on what is explicitly written in the text; do not
infer intent, and do not assume damage that is not in the text.
- When undecided, choose the single most likely code; do not produce any
value other than the five codes.
```
