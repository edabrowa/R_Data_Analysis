## Opis projektu
Projekt przedstawia porównanie nienadzorowanych metod dyskretyzacji cech ciągłych oraz zastosowanie wybranych technik redukcji wymiaru - analizy składowych głównych (PCA) i skalowania wielowymiarowego (MDS). Analiza obejmuje ocenę wpływu doboru cech i metod przedziałowania na separację klas, identyfikację głównych wymiarów różnicujących jakość życia w miastach oraz dwuwymiarowe odwzorowanie podobieństwa obserwacji w danych mieszanych.

Głównym celem było porównanie skuteczności metod dyskretyzacji, określenie optymalnej liczby składowych głównych oraz interpretacja zależności i skupisk uzyskanych po redukcji wymiaru. Projekt zrealizowano w ramach zajęć akademickich, a raport końcowy przygotowano w R Markdown.

## Zbiór danych
W analizie wykorzystano trzy zbiory danych:
- `iris` (pakiet `datasets`),
- `City Quality of Life` (dane z pliku uaScoresDataFrame.csv),
- `titanic_train` (pakiet `titanic`).

Dane `iris` zawierają pomiary długości i szerokości działki kielicha oraz płatka dla trzech gatunków irysów (*setosa*, *versicolor* i *virginica*). 
Dane `City Quality of Life` zawierają wskaźniki opisujące jakość życia w wybranych miastach.
Dane `titanic_train` zawierają wybrane charakterystyki opisujące pasażerów Titanica wraz z informacją o przeżyciu katastrofy.

## Zakres prac
- wstępna eksploracja i przygotowanie danych,
- obsługa danych brakujących (imputacja medianą oraz usunięcie pojedynczych niekompletnych obserwacji),
- wybór odpowiedniego podzbioru zmiennych (usunięcie identyfikatorów, wyodrębnienie cech ilościowych oraz dobór cech o skrajnej zdolności dyskryminacyjnej),
- porównanie nienadzorowanych metod dyskretyzacji na podstawie tabel kontyngencji i współczynnika zgodności,
- standaryzacja danych na potrzeby analizy PCA oraz wyznaczenie macierzy odmienności na potrzeby MDS,
- wyznaczenie składowych głównych wraz z analizą wektorów ładunków, wyjaśnionej i skumulowanej wariancji oraz korelacji zmiennych,
- redukcja wymiaru na bazie MDS i ocena jakości odwzorowania,
- wizualizacja i interpretacja wyników.

## Wykorzystane metody
### Dyskretyzacja cech ciągłych
Zastosowano i porównano cztery metody przedziałowania:
- dyskretyzację opartą na równych częstościach,
- dyskretyzację opartą na przedziałach o jednakowej szerokości,
- dyskretyzację opartą na algorytmie grupowania,
- dyskretyzację z wykorzystaniem przedziałów zdefiniowanych przez użytkownika.

### Redukcja wymiaru
Do analizy i wizualizacji danych wielowymiarowych wykorzystano:
- analizę składowych głównych (PCA) - w tym ocenę rozrzutu składowych, ładunków, wariancji skumulowanej, macierzy korelacji oraz dwuwykresu,
- klasyczne skalowanie wielowymiarowe (MDS) z odległością Gowera dla danych mieszanych oraz ocenę jakości odwzorowania za pomocą wskaźnika STRESS i diagramu Sheparda.

## Narzędzia i technologie
- R 
- R Markdown
- LaTeX
