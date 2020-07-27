## 1. Wykorzystane dane i jak je pozyskać [to do]

### 1.1. BDOT10k [to do]

### 1.2. NMT w formacie Arc/INFO ASCII GRID [to do to do to do]


## 2. Import danych

### 2.1. Elementy interfejsu z opisem

Okno gry z widocznymi elementami modyfikacji (w grze)

[[/img/UIgame.png|UI in game]]

Okno gry z widocznymi elementami modyfikacji (w edytorze map)

[[/img/UImapeditor.png|UI in map editor]]

W obu przypadkach w górnej części UI, na lewo od "ćwierkacza" widać szary globus oraz główne okno modyfikacji (widoczne poniżej przycisku). W edytorze map przyciski głównego okna modyfikacji mogą niewyświetlać się odpowiednio, co widać też na screenie.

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

Zaznaczając odpowiednie pola (pkt. 3 i 6) możemy wczytać sam teren z plików Arc/INFO ASCII GRID, samą BDOT10k lub oba elementy (interfejs zmusi nas do wczytania najpierw terenu – w innym przypadku elementy sieciowe z BDOT10k mogą nienaturalnie wciąć się w jego powierzchnie).

**BDOT10k**

W ramach opcji możemy wybrać zasięg wczytywanych danych, przewijając kółkiem myszy na polu z krawędzią boku (pkt. 4), wartości te odpowiadają polu gry o boku długości 1, 3, 5, 7 i 9 kratek.
Opcja ta może okazać się niezbędna np. jeśli wczytywany obszar będzie zawierał duże nagromadzenie obiektów jednego typu. 
Dla przykładu płoty bardzo szybko potrafią wykorzystać pełen zasób obiektów liniowych lub sieciowych (zależnie od tego czym są reprezentowane).

By proces importu przebiegł pomyślnie należy jeszcze określić ścieżkę do folderu w którym przechowywane są pliki .xml(gml) na dysku naszego komputera (pkt. 5).

**NMT w ASCII**

Nie posiada opcji wyboru, obrazy wczytywane są od razu dla całej mapy. Dla wartości "no data" przyjmowana jest średnia z całego bloku wykorzystanych obrazów.
By je zaimportować podobnie jak w przypadku BDOT10k najpierw należy podać ścieżkę do folderu przechowującego tym razem obrazy w formacie .asc (pkt. 7).


Po uzupełnieniu niezbędnych pól należy wcisnąć przycisk (lub przyciski; pkt. 8 i 9) importu i uzbroić się w cierpliwość, jako że pełny import z bazy danych może zająć nawet kilka minut (teren wczytuje się znacznie szybciej).

[[/img/loading1.png|Loading 1]]

[[/img/loading2.png|Loading 2]]

[[/img/loading3.png|Loading 3]]

Na koniec każdego z (max) dwóch etapów w logu gry (klawisz F7) powinna pokazać się informacja z krótkim podsumowaniem:

Dla NMT - "DEM imported":

[[/img/loadingNMTF7.png|Loading NMT log]]

Dla BDOT10k - "TDB loaded" (w tym przypadku, przy przekroczonej ilości obiektów typu prop, wcześniej pojawia się też na czerwono ilość obiektów których nie udało się wczytać), oraz podsumowanie wczytywania danych:

[[/img/loadingBDOTF7.png|Loading BDOT log]]

//pozwolę sobie pominąć milczeniem komentarze, które przeoczyłem przy wrzucaniu wersji na Steama -> [to do]


## 3. Dostosowywanie importowanych z BDOT10k obiektów

Pierwotna wersja modyfikacji zawierała model (translacje obiektów z bazy na obiekty gry) uwzględniający pierwsze dwie duże modyfikacje. 
Obecnie część obiektów została zamieniona lub usunięta tak by modyfikacja działała nawet na podstawowej wersji gry.

### 3.1 Dostosowywanie importowanych modeli na przykładzie budynków z klasy BUBD(_A):

By móc zmieniać obiekty wczytywane przez modyfikację, trzeba najpierw wygenerować plik z ustawieniami - uruchomić modyfikację.
Plik z ustawieniami (GMLParserPL.json) powinien pojawić się w folderze C:\Users\<UserName>\AppData\Local\Colossal Order\Cities_Skylines
Do jego edycji wystarczy nawet notatnik, ale polecam coś z formatowaniem plików .json np. https://jsonformatter.org/json-editor gdyż w notatniku wygląda to jakoś tak:


[[/img/notatnikJSON.png|JSON in notebook]]


Pierwszym elementem przechowywanym w pliku JSON są importowane klasy BDOT10k. 
Jeżeli usuniemy którąś z nich nie będzie ona wczytywana do gry np. jeśli usuniemy "BUBD_A" żadne budynki z tej klasy nie zostaną wczytane.


[[/img/vivaldiJSON.png|JSON in vivaldi]]


Kolejne elementy to różnego rodzaju słowniki obiektów. Wszystkie powinny wykonywać się "od szczegółu do ogółu" tj. jeżeli translator znajdzie obiekt we wcześniejszym, dokładniejszym słowniku nie będzie już szukał w kolejnych.
Klasa BUBD_A posiada 4 takie słowniki dla swojego translatora.


Pierwszy słownik "BUBD_A_IIPObj" pozwala na wczytanie obiektów po Identyfikatorze Informacji Przestrzennej (identyfikator ten powinien być unikalny, można go sprawdzić wewnątrz bazy). 

[[/img/BUBD_A_IIP.png|BUBD_A_IIP]]

Obecnie jest pusty jednak jeśli chcielibyśmy podmienić model konkretnego budynku może się przydać.
Dla przykładu jeśli chcielibyśmy zmienić model budynku o IIP = "272D6779-0D85-2027-E053-CA2BA8C0DDB4" na "L1 2x2 Detached06" wystarczy że uzupełnimy nawiasy w "BUBD_A_IIPObj":{} o odpowiedni fragment:

**"BUBD_A_IIPObj":{"272D6779-0D85-2027-E053-CA2BA8C0DDB4":"L1 2x2 Detached06"}**

każdy kolejny, dodawany w ten sposób do słownika, budynek wystarczy wtedy oddzielić przecinkami: 

{...,"[IIP]":"[OBIEKT GRY]",...}


Drugi i jednocześnie największy słownik, to słownik wielokluczowy który pozwala na wczytanie obiektów zgodnie z ich Funkcją Szczegółową, powierzchnią i ilością kondygnacji. 
Jeżeli w słowniku nie będzie obiektu o odpowiedniej ilości pięter lub o odpowiedniej powierzchni modyfikacja postara się przyporządkować najbliższy o odpowiedniej Funkcji Szczegółowej (zaczynając od powierzchni).

[[/img/BUBD_A_MKD.png|BUBD_A_MKD]]

**"BUBD_A_MKDObj":{"1110.Dj":{"64":{"1":"L1 1x1 Detached",...**

[[/img/FunSz.png|Funkcja Szczegółowa Budynku]]

W tym przypadku dla domu jednorodzinnego, o powierzchni około 64m2 i o jednej kondygnacji, w grze przypisany będzie obiekt o nazwie "L1 1x1 Detached".


Trzeci ze słowników przyporządkowuje Funkcjom Szczegółowym niewykorzystanym w poprzednim słowniku odpowiednie obiekty jednak już tylko po ich nazwie.

[[/img/BUBD_A_Fun.png|BUBD_A_Fun]]

**...,"1211.Rj":"L1 2x2 Shop02",...**

[[/img/FunSz2.png|Funkcja Szczegółowa Budynku 2]]

W tym przypadku dla restauracji w grze przypisany będzie obiekt o nazwie "L1 2x2 Shop02".


Ostatni ze słowników pozwala wczytywać obiekty jedynie po atrybucie xkod BDOT10k (skrót nazwy klasy + numerek) 
W tym przypadku (klasy BUBD_A) jest to swego rodzaju zabezpieczenie, sprawia że budynki z tej klasy (BUBD_A) zawsze powinny się pojawić, nawet jeżeli przypisany obiekt ma być przez to nieodpowiedni.

[[/img/BUBD_A_Obj.png|BUBD_A_Obj]]

**...,"BUBD20":"L3 1x1 Detached14",...**

Przypisuje budynkom o kodzie BUBD20 obiekt "L3 1x1 Detached14". Przypisuje ten sam obiekt dla 20 pozostałych (BUBD01-21)

Po edycji pliku należy go zapisać i podmienić pierwotny, wygenerowany przez modyfikację. Jeśli coś się popsuje, modyfikacja powinna wygenerować nowy plik jeżeli nie będzie go w folderze docelowym.
W klasach mogą występować też inne słowniki, ale główny sposób edycji obiektów pozostaje niezmienny.


## 4. Opis wybranych komponentów i wyjaśnienia [to do]

- obecnie wykorzystywane klasy bdot
- obecny model
- obracanie obiektów
- inne