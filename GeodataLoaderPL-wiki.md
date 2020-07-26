## 1. Wykorzystane dane i jak je pozyskać [to do]

### 1.1. BDOT10k [to do]

### 1.2. NMT w formacie Arc/INFO ASCII GRID [to do to do to do]


## 2. Import danych

### 2.1. Elementy interfejsu z opisem

Okno gry z widocznymi elementami modyfikacji (w grze)

[[/img/UIgame.png|UI in game]]

Okno gry z widocznymi elementami modyfikacji (w edytorze map)

[[/img/UImapeditor.png|UI in map editor]]

W obu przypadkach w górnej części UI, na lewo od "ćwierkacza" widać szary globus. Jest to przycisk umożliwiający pokazywanie i chowanie głównego okna ustawień. W przypadku głównego okna modyfikacji w edytorze map, przyciski mogą nie wyświetlać się odpowiednio, co widać też na screenie.

Główne okno modyfikacji

[[/img/UImainwindow.png|UI main window]]

1. Współrzędna X w układzie odniesienia BDOT10k / NMT (PUWG92)
2. Współrzędna Y w układzie odniesienia BDOT10k / NMT (PUWG92)
3. Przycisk włączający / wyłączający wykorzystanie BDOT10k
4. Kontrolka umożliwiająca zmianę wielkości importowanego z BDOT10k obszaru (zaczynając od centrum obszaru gry)
5. Pole tekstowe umożliwiające wprowadzenie ścieżki do folderu z danymi BDOT10k
6. Przycisk włączający / wyłączający wykorzystanie NMT w Arc/INFO ASCII GRID
7. Pole tekstowe umożliwiające wprowadzenie ścieżki do folderu z danymi NMT
8. Przycisk umożliwiający import BDOT10k
9. Przycisk umożliwiający import NMT 

### 2.2. Instrukcja

Jeżeli modyfikacja została poprawnie dodana do gry, w samej grze i w edytorze map powinniśmy ujrzeć wspomniany wcześniej szary „globusik”. Kliknięcie na niego otwiera i zamyka główne okno modyfikacji.

[[/img/UInotclicked.png|Main UI button not clicked]]

[[/img/UIgame.png|Main UI button clicked]]

Posiadając już niezbędne dane z bazy i/lub odpowiednie obrazy na dysku należy, jeśli jeszcze tego nie zrobiliśmy, określić punkt środkowy pożądanego obszaru. Można to zrobić np. na geoportalu (https://mapy.geoportal.gov.pl/).

[[/img/geoportal.png|Geoportal gov pl coordinates]]

Następnie należy wprowadzić te współrzędne X i Y do odpowiednich pól okna modyfikacji, oddzielając miejsca dziesiętne kropką (pkt. 1 i 2).

Zaznaczając odpowiednie pola (pkt. 3 i 6) możemy wczytać sam teren z plików Arc/INFO ASCII GRID, samą BDOT10k lub oba elementy (interfejs zmusi nas do wczytania najpierw terenu – w innym przypadku elementy sieciowe z BDOT10k mogą nienaturalnie się wciąć w jego powierzchnie).

**BDOT10k**

W ramach opcji możemy wybrać zasięg wczytywanych danych, przewijając kółkiem myszy na polu z krawędzią boku (pkt. 4), wartości te odpowiadają polu gry o boku długości 1, 3, 5, 7 i 9 kratek.
Opcja ta może okazać się niezbędna np. jeśli wczytywany obszar będzie zawierał duże nagromadzenie obiektów jednego typu. 
Dla przykładu płoty bardzo szybko potrafią wykorzystać pełen zasób obiektów liniowych lub sieciowych (zależnie od tego czym są reprezentowane).

By proces importu przebiegł pomyślnie należy jeszcze określić ścieżkę do pliku w którym przechowywane są pliki .xml(gml) na dysku naszego komputera (pkt. 5).

**NMT w ASCII**

Nie posiada opcji wyboru, obrazy wczytywane są od razu dla całej mapy. Dla wartości "no data" przyjmowana jest średnia z całego bloku wykorzystanych obrazów.
By je zaimportować podobnie jak w przypadku BDOT10k najpierw należy podać ścieżkę do pliku przechowującego tym razem obrazy w formacie .asc (pkt. 7).


Po uzupełnieniu niezbędnych pól należy wcisnąć przycisk (lub przyciski; pkt. 8 i 9) importu i uzbroić się w cierpliwość, jako że pełny import z bazy danych może zająć nawet kilka minut (teren wczytuje się znacznie szybciej).

[[/img/loading1.png|Loading 1]]

[[/img/loading2.png|Loading 2]]

[[/img/loading3.png|Loading 3]]

Na koniec każdego z (max) dwóch etapów w logu gry (klawisz F7) powinna pokazać się informacja z krótkim podsumowaniem:

Dla NMT - "DEM imported":

[[/img/loadingNMTF7.png|Loading NMT log]]

Dla BDOT10k - "TDB loaded" (w tym przypadku, przy przekroczonej ilości obiektów typu prop, wcześniej pojawia się też na czerwono ilość obiektów których nie udało się wczytać), oraz podsumowanie wczytanych danych:

[[/img/loadingBDOTF7.png|Loading BDOT log]]

//pozwolę sobie pominąć milczeniem komentarze, które przeoczyłem przy wrzucaniu wersji na steama -> [to do]


## 3. Dostosowywanie importowanych z BDOT10k obiektów

Pierwotna wersja modyfikacji zawierała model (translacje obiektów z bazy na obiekty gry) uwzględniający pierwsze dwie duże modyfikacje. 
Obecnie część obiektów została zamieniona, lub usunięta tak by modyfikacja działała nawet na podstawowej wersji gry.

### Dostosowywanie importu na przykładzie budynków: [to do]


## 4. Opis wybranych komponentów i wyjaśnienia [to do]

- obecnie wykorzystywane klasy bdot
- obecny model?
- obracanie obiektów
- inne