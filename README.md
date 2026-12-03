# Titanic - klasyfikacja przeżywalności pasażerów

Projekt uczenia maszynowego polegający na przewidywaniu, czy pasażer Titanica przeżył katastrofę. Projekt został wykonany w Pythonie z wykorzystaniem bibliotek do analizy danych i uczenia maszynowego.

## Cel projektu

Celem jest zbudowanie i porównanie modeli klasyfikacyjnych przewidujących wartość zmiennej `Survived`:

- `0` – pasażer nie przeżył,
- `1` – pasażer przeżył.

Projekt bazuje na danych z konkursu [Titanic - Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic) na platformie Kaggle.

## Zastosowane technologie

- Python
- Jupyter Notebook
- NumPy
- pandas
- Matplotlib
- SciPy
- scikit-learn

## Struktura projektu

```text
titanic-classification/
├── data/                         # lokalne dane (nie są dodawane do repozytorium)
├── notebooks/
│   └── titanic.ipynb              # analiza danych i budowa modeli
├── .gitignore
├── README.md
└── requirements.txt
```

Notebook odczytuje pliki `train.csv` i `test.csv` z bieżącego katalogu roboczego. Jeżeli przechowujesz je w folderze `data/`, zmień ścieżki w komórkach `pd.read_csv()` albo umieść pliki w katalogu głównym projektu.

## Przygotowanie środowiska

Zalecane jest użycie osobnego środowiska wirtualnego.

### 1. Sklonuj repozytorium

```bash
git clone <URL_REPOZYTORIUM>
cd titanic-classification
```

### 2. Utwórz i aktywuj środowisko wirtualne

Linux / macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Windows PowerShell:

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Zainstaluj zależności

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Przygotuj dane

Pobierz pliki danych z konkursu Kaggle i umieść `train.csv` oraz `test.csv` w katalogu głównym projektu.

Pliki danych i wygenerowany `submission.csv` są pomijane przez Git zgodnie z konfiguracją `.gitignore`.

### 5. Uruchom notebook

```bash
jupyter notebook
```

Otwórz `notebooks/titanic.ipynb` i wykonuj komórki po kolei od początku.

## Etapy projektu

1. **Wczytanie i wstępna inspekcja danych** – sprawdzenie struktury zbioru, typów kolumn i brakujących wartości.
2. **Czyszczenie danych** – obsługa brakujących wartości i przygotowanie danych do analizy.
3. **EDA (Exploratory Data Analysis)** – analiza rozkładu przeżywalności oraz zależności między przeżyciem a wybranymi cechami, m.in. płcią, klasą biletu, wiekiem, ceną biletu i wielkością rodziny.
4. **Feature engineering** – utworzenie dodatkowych cech, m.in. `family_size`, `is_alone`, `age_group` i `title`.
5. **Preprocessing** – własny transformer `TitanicFeatureEngineer`, kodowanie zmiennych kategorycznych i skalowanie zmiennych numerycznych w ramach `Pipeline`.
6. **Trenowanie modeli bazowych** – Logistic Regression, Decision Tree, Random Forest oraz SVM.
7. **Optymalizacja hiperparametrów** – wykorzystanie `GridSearchCV`, 5-krotnej walidacji krzyżowej (`cv=5`) i metryki F1.
8. **Porównanie modeli** – ocena wyników CV oraz wyników na wydzielonym zbiorze walidacyjnym.
9. **Predykcja** – ponowne trenowanie wybranego modelu na pełnym zbiorze treningowym i wygenerowanie `submission.csv`.

## Wyniki

Najlepszy wynik na wydzielonym zbiorze walidacyjnym uzyskała regresja logistyczna:

| Metryka | Wynik |
|---|---:|
| Accuracy | 0.8371 |
| Precision | 0.8197 |
| Recall | 0.7353 |
| F1-score | 0.7752 |

Porównywane algorytmy:

- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)

Po przesłaniu pliku `submission.csv` na Kaggle uzyskano wynik około **78%** (zgodnie z wynikiem odnotowanym podczas pracy nad projektem).

## Uwagi

- Wyniki walidacyjne zależą od podziału danych i zastosowanych cech.
- `GridSearchCV` wykonuje preprocessing wewnątrz Pipeline, dzięki czemu transformacje są dopasowywane osobno w każdej części walidacji krzyżowej.
- Pliki danych Kaggle nie są dołączone do repozytorium. Należy pobrać je samodzielnie ze strony konkursu.
