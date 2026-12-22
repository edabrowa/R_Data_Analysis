## Opis projektu
Projekt przedstawia porównanie zaawansowanych metod uczenia maszynowego w zadaniach klasyfikacji oraz analizy skupień. Analiza koncentruje się na metodach uczenia zespołowego, metodzie wektorów nośnych (SVM) oraz wybranych algorytmach grupowania.

Głównym celem było porównanie skuteczności algorytmów, dostrojenie wybranych hiperparametrów, ocena wydajności modeli oraz interpretacja uzyskanych wyników. Projekt został zrealizowany w ramach zajęć akademickich, a raport końcowy przygotowano w R Markdown.

## Zbiór danych
W analizie wykorzystano zbiór `Glass` z pakietu `mlbench`. 

Dane zawierają pomiary składu chemicznego próbek szkła pobranych na potrzeby analizy kryminalistycznej. Zadanie polegało na klasyfikacji rodzajów szkła oraz zbadaniu ich naturalnego grupowania za pomocą metod bez nadzoru.

## Zakres prac
- wstępna eksploracja, przygotowanie oraz standaryzacja danych,
- podział zbioru na część uczącą i testową,
- budowa i porównanie modeli uczenia zespołowego,
- porównanie modeli SVM z różnymi funkcjami jądrowymi oraz strojenie parametrów,
- przeprowadzenie grupowania i redukcji wymiarowości,
- ocena jakości klasyfikacji i grupowania przy użyciu wskaźników wewnętrznych i zewnętrznych,
- wizualizacja i interpretacja wyników.

## Wykorzystane metody
### Klasyfikacja
Zaimplementowano i porównano:
- drzewo klasyfikacyjne,
- Bagging,
- Boosting,
- las losowy,
- metodę wektorów nośnych (SVM) z różnymi typami funkcji jądrowej.

### Analiza skupień i redukcja wymiarowości
Zaimplementowano:
- algorytm PAM,
- grupowanie hierarchiczne AGNES,
- analizę głównych składowych (PCA).

Jakość grupowania oceniono za pomocą:
- indeksu Silhouette,
- wskaźników zgodności z rzeczywistymi klasami.

## Narzędzia i technologie
- R
- R Markdown
- LaTeX
