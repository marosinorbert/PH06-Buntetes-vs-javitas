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

## Futtatás

1. Klónozd a GitHub-repozitóriumot.
2. Telepítsd a szükséges függőségeket:

   pip install -r requirements.txt

3. Nyisd meg a PH06_Buntetes_vs_javitas.ipynb fájlt
   Visual Studio Code-ban.

4. Válaszd ki a Python kernelt.

5. Futtasd le a notebook összes celláját.

## Leadandók

- PH06_Buntetes_vs_javitas.ipynb
- results/expected_vs_obtained.csv
- report.md

A további kísérleti eredmények és ábrák szintén
megtalálhatók a repositoryban.