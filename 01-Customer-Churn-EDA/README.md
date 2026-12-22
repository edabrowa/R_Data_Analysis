## Opis projektu
Projekt przedstawia eksploracyjną analizę danych klientów operatora telekomunikacyjnego. Analiza obejmuje przygotowanie i ocenę jakości zbioru, charakterystykę rozkładów zmiennych ilościowych i jakościowych, badanie zależności między cechami oraz porównanie profili klientów lojalnych i tych, którzy zrezygnowali z usług.

Głównym celem było rozpoznanie struktury danych, wskazanie cech najsilniej różnicujących grupy klientów pod względem odejścia oraz sformułowanie wniosków wskazujących podjęcie odpowiednich działań w celu utrzymanie klienta. Projekt zrealizowano w ramach zajęć akademickich, a raport końcowy przygotowano w R Markdown.

## Zbiór danych
W analizie wykorzystano zbiór `Telco Customer Churn` (dane z pliku WA_Fn-UseC_-Telco-Customer-Churn.csv).

Dane te zawierają informacje o klientach firmy telekomunikacyjnej - m.in. dane demograficzne, staż klienta, rodzaj umowy, sposób płatności, wykorzystywane usługi główne i dodatkowe, opłaty miesięczne i całkowite oraz informację o rezygnacji z usług.

## Zakres prac
- wstępna eksploracja i przygotowanie danych,
- obsługa braków danych,
- identyfikacja i usunięcie zmiennych nieinformatywnych,
- analiza opisowa zmiennych ilościowych oraz jakościowych,
- wizualizacja rozkładów zmiennych i zależności między nimi,
- analiza porównawcza zmiennych przy podziale na klientów lojalnych i tych, którzy odeszli,
- interpretacja wyników oraz sformułowanie wniosków dotyczących przyczyn rezygnacji i możliwych działań zapobiegawczych.

## Wykorzystane metody
- eksploracyjna analiza danych (EDA), 
- statystyki opisowe (miary położenia, odchylenie standardowe, rozstęp i rozstęp międzykwartylowy, współczynnik zmienności, skośność, kurtoza oraz współczynnik korelacji liniowej), 
- analiza braków danych, 
- wizualizacja danych (histogramy, wykresy pudełkowe, estymatory jądrowe gęstości, wykresy słupkowe oraz wykresy rozrzutu).

## Narzędzia i technologie
- R
- R Markdown
- LaTeX
