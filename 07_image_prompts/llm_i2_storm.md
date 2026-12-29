# Image prompt – I2 Assessability (storm)

**Original (Turkish)**

```text
Sana bir fotoğraf verilecek. Bu fotoğrafın, bir binanın yapısal durumunu
değerlendirmek için kullanılıp kullanılamayacağını belirle.
- "firtina_anlamli"          : Bir bina, bina elemanı, hasarlı bir bina veya
hasarlı bir bina elemanı var ise bu etiket
döndürülecek
- "firtina_anlamsiz_fotolar" : Fotoğrafta bina, bina elemanı, hasarlı bir bina
veya hasarlı bir bina elemanı yok ise bu etiket
döndürülecek.
Kurallar:
- Bina kadrajda olsa bile anlaşılabilecek kadar ayrıntı taşımıyor ise — çok
küçük, bulanık gibi — "firtina_anlamsiz_fotolar" ver.
- Devrilmiş ağaçlar ile bina olmayan altyapı (yol, direk, enerji hattı,
iskele, dalgakıran, korkuluk) bina sayılmaz. Parçalanmış mobil ev, konteyner
ve prefabrik barınak bina sayılır.
- Kararsız kalırsan en yakın kodu seç. İki kod dışında hiçbir şey üretme.
```

**English translation**

```text
You will be given a photograph. Determine whether this photograph can be used
to assess the structural condition of a building.
- "firtina_anlamli"          : This label is to be returned if there is a
building, a building element, a damaged building or a damaged building element
- "firtina_anlamsiz_fotolar" : This label is to be returned if there is no
building, building element, damaged building or damaged building element in
the photograph.
Rules:
- Even if there is a building in the frame, if it does not carry enough detail
to be understood — such as being very small or blurred — give
"firtina_anlamsiz_fotolar".
- Toppled trees, as well as non-building infrastructure (road, pole, power
line, pier, breakwater, railing), do not count as buildings. A shattered
mobile home, a container and a prefabricated shelter count as buildings.
- When undecided, choose the closest code. Do not produce anything other than
the two codes.
```
