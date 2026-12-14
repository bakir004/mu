# Detekcija prevarnih finansijskih transakcija — Projekat iz Mašinskog učenja

Repozitorij sadrži kompletan kod (`projekat.ipynb`), pripremljene skupove podataka (`pripremljeni_podaci/`) i LaTeX/Overleaf dokumentaciju (`overleaf/`) za projekat detekcije prevarnih transakcija kreditnim karticama (*Kaggle Credit Card Transactions Fraud Detection*).

## Struktura repozitorija

```text
.
├── projekat.ipynb                  # Glavna Jupyter bilježnica (odjeljci 1.1 – 2.3)
├── pripremljeni_podaci/
│   ├── fraud_balanced_prepared.npz # Balansirani skup (15.012 redova, omjer 1:1)
│   ├── fraud_15k_prepared.npz      # Nebalansirani stratifikovani uzorak (15.000 redova, 0,58% prevara)
│   └── README.md                   # Opis pripremljenih .npz datoteka
├── overleaf/
│   ├── main.tex                    # Glavni LaTeX dokument
│   ├── poglavlja/                  # Poglavlja 01_1 – 02_3 (uključujući 02_2_knn.tex i 02_3_ansambl.tex)
│   └── slike/                      # Svi generisani PNG grafikoni (180 DPI)
├── pyproject.toml                  # Python zavisnosti
└── uv.lock                         # Zaključane verzije paketa
```

## Modeli i raspodjela rada (2.1 – 2.3)

| Dio | Algoritam / Zadatak | Odgovorni član | Poglavlje u LaTeX-u |
|---|---|---|---|
| 2.2 | Stablo odlučivanja (`DecisionTreeClassifier`) | Aldin Velić | `overleaf/poglavlja/02_2_stablo_odlucivanja.tex` |
| 2.2 | Logistička regresija (`LogisticRegression`) | Bakir Činjarević | `overleaf/poglavlja/02_2_logisticka_regresija.tex` |
| 2.2 | SVM s RBF jezgrom (`SVC`) | Danijal Alibegović | `overleaf/poglavlja/02_2_svm_rbf.tex` |
| 2.2 | Metoda k najbližih susjeda (`KNeighborsClassifier`) | Haris Macić | `overleaf/poglavlja/02_2_knn.tex` |
| 2.2 | Višeslojni perceptron (`MLPClassifier`) | Kerim Hajdar | `overleaf/poglavlja/02_2_viseslojni_perceptron.tex` |
| 2.3 | Poređenje modela i ansambl (`Stacking` / `Soft Voting`) | Grupni rad | `overleaf/poglavlja/02_3_ansambl.tex` |

## Sažetak rezultata za 2.2 (k-NN) i 2.3 (Ansambl)

### 2.2 Metoda k najbližih susjeda (k-NN) — Haris Macić
- **Dodatna priprema specifična za k-NN:** dokazano je da bez skaliranja CV AP pada sa `0,908` na `0,633` (balansirani) i sa `0,136` na `0,006` (nebalansirani). Uklanjanje visoko-kardinalnih kategorija (`merchant`, `job`, `state`) smanjuje dimenzionalnost na 26 kolona uz `StandardScaler`.
- **Balansiranje (nebalansirani skup):** poređenje `RUS`, `ROS` i `SMOTE` (`1:10`, `1:2`, `1:1`) unutar `imblearn` `Pipeline`-a pokazuje da **RUS 1:10** daje najbolje rezultate (CV F1 `0,321` naspram `0,080` bez balansiranja; CV AP `0,235` naspram `0,136`). Objašnjeno je i specifično ponašanje ROS-a kod k-NN-a (duplikati na udaljenosti 0).
- **Podešavanje (`GridSearchCV`):** pobjeđuje **Manhattan ($L_1$) udaljenost** s **`weights='distance'`**:
  - Balansirani ($k=21$, prag `0,570`): Test F1 `0,915`, Kappa `0,828`, ROC AUC `0,972`, AP `0,973`.
  - Nebalansirani ($k=15$, RUS `1:10`, prag `0,520`): Test F1 `0,320`, Preciznost `0,500`, ROC AUC `0,851`, AP `0,383` (najveći pojedinačni testni AP).

### 2.3 Poređenje modela i ansambl klasifikator (Grupni rad)
Svih pet podešenih modela iz 2.2 upakovano je u zasebne `Pipeline` / `ImbPipeline` objekte i ocijenjeno na istoj `60 : 20 : 20` podjeli (`random_state=42`). Kroz 4 iteracije upoređeni su `Hard Voting`, `Soft Voting` (jednaki i težinski) i `StackingClassifier` (sa svih 5 i sa 3 najjača modela):

- **Balansirani skup — izabran `Stacking (DT + MLP + SVM, LR C=1)` (prag `0,707`):**
  - Test F1 **`0,982`** (najbolji bazni: `0,974`), Kappa **`0,965`** (`0,949`), ROC AUC **`0,997`**, AP **`0,997`**.
  - Broj pogrešnih klasifikacija smanjen sa `77` (MLP) i `78` (Stablo) na samo **`53`** (pad grešaka za ~31%).
- **Nebalansirani skup — izabran `Soft Voting (svih 5, težinski)` (prag `0,332`):**
  - 5-struka CV (razvojni dio): F1 **`0,641 ± 0,119`**, ROC AUC **`0,953 ± 0,023`**, AP **`0,661 ± 0,206`**.
  - Test: najveći testni AP **`0,458`** (nadmašuje sve bazne modele: k-NN `0,383`, MLP `0,296`, SVM `0,271`, Stablo `0,246`, LR `0,167`), osjetljivost **`0,471`** (8/17 prevara) i ROC AUC **`0,867`** (naspram `0,653` kod Stabla).

## Pokretanje lokalno

### 1. Instalacija okruženja (`uv`)
```bash
# Ako uv nije instaliran (macOS / Homebrew):
brew install uv

# Instalacija svih tačnih verzija paketa iz uv.lock:
uv sync
```

### 2. Pokretanje Jupyter bilježnice
```bash
uv run jupyter lab projekat.ipynb
# ili:
uv run jupyter notebook projekat.ipynb
```
> Odjeljci `2.2 Metoda k najbližih susjeda` i `2.3 Poređenje modela i izgradnja ansambl klasifikatora` su **potpuno samostalni** — mogu se pokrenuti direktno bez ponovnog izvršavanja ranijih ćelija.

### 3. Kompajliranje PDF izvještaja (Overleaf)
1. Uploadujte direktorij `overleaf/` (ili sinhronizujte GitHub repozitorij) u Overleaf.
2. Postavite **Compiler = pdfLaTeX** i **Main document = `main.tex`**.
3. Kliknite **Recompile** za generisanje finalnog PDF-a sa svim tabelama i slikama.
