## Opis projektu 
Projekt przedstawia porównanie klasycznych metod klasyfikacji oraz schematów oceny dokładności modeli. Analiza obejmuje zarówno klasyfikację na bazie modelu regresji liniowej, jak i wielokryterialne porównanie wybranych klasyfikatorów pod kątem skuteczności i stabilności estymacji błędów.

Głównym celem była ocena dokładności algorytmów przy różnych parametrach oraz podzbiorach cech, porównanie metod oceny jakości klasyfikacji oraz interpretacja uzyskanych wyników. Projekt zrealizowano w ramach zajęć akademickich, a raport końcowy przygotowano w R Markdown.

## Zbiór danych
W analizie wykorzystano dwa zbiory danych:
- `iris` (pakiet `datasets`),
- `Glass` (pakiet `mlbench`).

Dane `iris` zawierają pomiary długości i szerokości działki kielicha oraz płatka dla trzech gatunków irysów (*setosa*, *versicolor* i *virginica*).
Dane `Glass` zawierają pomiary składu chemicznego próbek szkła pobranych na potrzeby analizy kryminalistycznej.

## Zakres prac
- wstępna eksploracja i przygotowanie danych,
- standaryzacja danych na potrzeby metod wrażliwych na skalę,
- podział zbiorów na część uczącą i testową,
- konstrukcja klasyfikatorów oraz badanie wpływu rozszerzenia przestrzeni cech,
- analiza wpływu doboru parametrów i różnych podzbiorów zmiennych na skuteczność modeli
- porównanie dokładności przy użyciu pojedynczego podziału oraz metod resamplingowych,
- wizualizacja i interpretacja wyników.

## Wykorzystane metody
### Klasyfikacja
Zaimplementowano i porównano:
- regresję liniową z binarnym kodowaniem klas (w wariancie podstawowym oraz ze składnikami wielomianowymi stopnia 2),
- metodę *k*-najbliższych sąsiadów dla różnych wartości parametru *k*,
- drzewo klasyfikacyjne (w tym przycinanie na podstawie parametru złożoności `cp` i reguły 1SE),
- naiwny klasyfikator bayesowski (wariant klasyczny oraz z jądrową estymacją gęstości).

### Ocena dokładności i jakości modeli
Skuteczność klasyfikatorów oceniono za pomocą:
- macierzy pomyłek oraz błędu i dokładności klasyfikacji na zbiorze uczącym i testowym,
- 10-krotnej walidacji krzyżowej,
- metody bootstrap,
- schematu bootstrap .632+.

## Narzędzia i technologie
- R
- R Markdown
- LaTeX
