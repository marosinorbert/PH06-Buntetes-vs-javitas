# P-H06 – Büntetés vs. javítás

## Projekt leírása

A projekt célja két genetikus algoritmus összehasonlítása
egy 0–1 hátizsák-probléma megoldásán keresztül.

A vizsgálat során két megközelítést alkalmazunk:

- Penalty: büntetésalapú megoldás.
- Repair: javító operátort alkalmazó megoldás.

## Probléma

- Tárgyak száma: 20
- Hátizsák kapacitása: 148
- Optimális érték: 450

## Kísérleti követelmények

- Legalább 20 független futás változatonként.
- Azonos kiértékelési költségvetés.
- Az eredmények statisztikai összehasonlítása.
- Medián és IQR számítása.
- Boxplot ábra készítése.

## Technológiák

- Python
- NumPy
- Matplotlib
- Colab notebook

## Eredmények

A 20-20 futtatás alapján mindkét algoritmusváltozat
450-es medián megoldásértéket ért el.

Mindkét változat teljesítette a 97%-os követelményt.

### Eredményábrák

- `figures/boxplot.png`
- `figures/convergence.png`

### Eredményfájlok

- `results/experiment_results.csv`
- `results/median_iqr_comparison.csv`
- `results/expected_vs_obtained.csv`

A részletes értelmezés a `report.md` fájlban található.