# Analiza danych w R
## O repozytorium
Repozytorium gromadzi cztery projekty z eksploracji i analizy danych zrealizowane w środowisku **R** i udokumentowane w postaci raportów **R Markdown** (kod źródłowy `.Rmd` oraz wygenerowane sprawozdania `.pdf`). Materiały obejmują kolejne etapy typowego procesu pracy z danymi:
- eksploracyjną analizę danych (EDA) i ocenę jakości zbioru,
- dyskretyzację cech ciągłych oraz redukcję wymiaru (PCA, MDS),
- budowę, walidację i porównanie modeli klasyfikacyjnych,
- uczenie zespołowe, metodę wektorów nośnych (SVM) oraz analizę skupień.

Sprawozdania zostały przygotowane w ramach zaliczenia kursu akademickiego **Eksploracja danych**, a każde z nich zawiera opis danych, przeprowadzone analizy, wizualizacje oraz interpretację wyników.

## Przegląd projektów
| Nr | Projekt | Zakres i kluczowe metody | Zbiory danych |
| :--- | :--- | :--- | :--- |
| 1 | **Eksploracyjna analiza danych klientów telekomunikacyjnych** | Weryfikacja jakości i braków danych, statystyki opisowe, korelacje, wizualizacja rozkładów, porównanie profili klientów pod kątem odejścia | `WA_Fn-UseC_-Telco-Customer-Churn.csv` |
| 2 | **Dyskretyzacja cech ciągłych i redukcja wymiaru** | Nienadzorowane metody dyskretyzacji (*equal frequency*, *equal width*, *k-means*, *fixed*), PCA (ładunki, skumulowana wariancja, biplot), MDS z odległością Gowera (wskaźnik STRESS, diagram Sheparda) | `iris` (`datasets`), `uaScoresDataFrame.csv`, `titanic_train` (`titanic`) |
| 3 | **Klasyfikacja liniowa i porównanie klasyfikatorów** | Klasyfikacja na bazie regresji liniowej, porównanie *k*-NN, drzew klasyfikacyjnych i naiwnego klasyfikatora Bayesa (w tym z estymacją jądrową); ocena błędów (`cv`, `boot`, `.632+`) oraz wpływ doboru cech i parametrów | `iris` (`datasets`), `Glass` (`mlbench`) |
| 4 | **Zaawansowane metody klasyfikacji i analiza skupień** | Uczenie zespołowe (*bagging*, *boosting*, *random forest*), SVM (porównanie różnych typów jąder i strojenie parametrów); grupowanie PAM i AGNES (*average*, *single*, *complete linkage*), ocena grupowania na podstawie indeksu Silhouette oraz wskaźników zgodności, analiza medoidów | `Glass` (`mlbench`) |

## Narzędzia i technologie
- R
- R Markdown
- LaTeX

## Źródła danych
- **`WA_Fn-UseC_-Telco-Customer-Churn.csv`** - dostępne do pobrania pod adresem [GitHub](https://github.com/treselle-systems/customer_churn_analysis/blob/master/WA_Fn-UseC_-Telco-Customer-Churn.csv).
- **`uaScoresDataFrame.csv`** - dostępne do pobrania pod adresem [Kaggle](https://www.kaggle.com/datasets/orhankaramancode/city-quality-of-life-dataset).

## Autorzy
- Katarzyna Bednarkiewicz - [GitHub](https://github.com/kbednarkiewicz)
- Ewelina Dąbrowa - [GitHub](https://github.com/edabrowa)
