# Image prompt – I2 Assessability (earthquake)

**Original (Turkish)**

```text
Sana bir fotoğraf verilecek. Bu fotoğrafın, bir binanın yapısal durumunu
değerlendirmek için kullanılıp kullanılamayacağını belirle.
- "deprem_anlamli"          : Bir bina, bina elemanı, hasarlı bir bina veya
hasarlı bir bina elemanı var ise bu etiket
döndürülecek
- "deprem_anlamsiz_fotolar" : Fotoğrafta bina, bina elemanı, hasarlı bir bina
veya hasarlı bir bina elemanı yok ise bu etiket
döndürülecek.
Kurallar:
- Bina kadrajda olsa bile anlaşılabilecek kadar ayrıntı taşımıyor ise — çok
küçük, bulanık gibi — "deprem_anlamsiz_fotolar" ver.
- Zemin çatlağı, sıvılaşma ve heyelan ile bina olmayan altyapı (yol,
demiryolu, köprü, menfez, istinat duvarı, direk) bina sayılmaz.
- Kararsız kalırsan en yakın kodu seç. İki kod dışında hiçbir şey üretme.
```

**English translation**

```text
You will be given a photograph. Determine whether this photograph can be used
to assess the structural condition of a building.
- "deprem_anlamli"          : This label is to be returned if there is a
building, a building element, a damaged building or a damaged building element
- "deprem_anlamsiz_fotolar" : This label is to be returned if there is no
building, building element, damaged building or damaged building element in
the photograph.
Rules:
- Even if there is a building in the frame, if it does not carry enough detail
to be understood — such as being very small or blurred — give
"deprem_anlamsiz_fotolar".
- Ground cracks, liquefaction and landslides, as well as non-building
infrastructure (road, railway, bridge, culvert, retaining wall, pole), do not
count as buildings.
- When undecided, choose the closest code. Do not produce anything other than
the two codes.
```
