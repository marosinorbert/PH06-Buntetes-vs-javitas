# P-H06 – Büntetés vs. javítás
## Kísérleti eredmények és értelmezés

### 1. A kísérlet célja

A kísérlet célja a büntetésalapú és a javító operátort
alkalmazó genetikus algoritmus összehasonlítása volt
egy 20 tárgyból álló 0–1 hátizsák-problémán keresztül.

A hátizsák kapacitása 148, az optimális megoldás értéke 450.

### 2. Kísérleti beállítások

- Populációméret: 60
- Generációk száma: 300
- Keresztezési valószínűség: 0.9
- Mutációs valószínűség: 0.05
- Elitizmus: 1
- Tournament méret: 3
- Futtatások száma: 20 algoritmusonként
- Kiértékelési költségvetés: 18060 futásonként

Mindkét változat ugyanazokat az előre rögzített
véletlenmagokat használta.

### 3. Eredmények

| Mutató | Penalty | Repair |
|---|---:|---:|
| Futtatások száma | 20 | 20 |
| Medián | 450 | 450 |
| Q1 | 450 | 450 |
| Q3 | 450 | 450 |
| IQR | 0 | 0 |
| Medián teljesítmény | 100% | 100% |

### 4. Értelmezés

A kísérlet során mindkét algoritmusváltozat 20 független
futtatáson keresztül került összehasonlításra.

A Penalty és a Repair változat egyaránt 450-es medián
megoldásértéket ért el, ami az optimális érték 100%-a.

A Repair változat mediánja megegyezik a Penalty változat
mediánjával, így teljesíti az előírt összehasonlítási feltételt.

Mindkét algoritmus teljesítette a minimálisan elvárt
97%-os eredményt.

A Q1 és Q3 értéke mindkét változatnál 450, ezért az
interkvartilis terjedelem nulla, ami a középső 50%
eredményeinek teljes egyezését mutatja.

Az eredmények alapján egyik módszer sem mutatott előnyt
a végső medián megoldásminőség tekintetében.

### 5. Konvergencia és futási idő

A 97%-os célértéket a Penalty változat mediánosan
660 kiértékelés, míg a Repair változat 300 kiértékelés
után érte el.

A mért futási idők mediánja a Penalty esetében
0,256 másodperc, a Repair esetében 0,351 másodperc volt.

A Repair operátor tehát kevesebb kiértékelés mellett
érte el a célértéket, ugyanakkor a javítási műveletek
nagyobb számítási időt igényeltek.

A futási idők a használt számítógép és futtatási
környezet teljesítményétől is függnek.

### 6. Következtetés

Mindkét algoritmus teljesítette az elvárt minőségi
követelményeket. A végső medián alapján azonos
teljesítményt nyújtottak.

A Repair változat gyorsabban érte el a 97%-os
megoldási küszöböt kiértékelésszám alapján, míg
a Penalty változat rövidebb medián futási idővel
rendelkezett.
