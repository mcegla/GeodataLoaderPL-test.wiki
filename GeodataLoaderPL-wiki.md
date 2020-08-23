## 1. Wykorzystane dane i jak je pozyskać

### 1.1. BDOT10k

Czyli Baza Danych Obiektów Topograficznych o szczegółowości odpowiadającej mapie topograficznej w skali 1:10000.
Najprościej można powiedzieć, że to baza danych dzięki której w Polsce powstają klasyczne mapy np. mapy turystyczne.
Jej aktualność może być obecnie niezadowalająca (w dużej części to nadal 2012-2013r.), ale obecnie (2020r.) jest powoli aktualizowana.

Jako, że jest to baza danych jej wygląd będzie zależał od tego jakie znaczki sobie dobierzemy, najczęściej jednak prezentowana jest w taki sposób (screen z geoportalu): 

[[/img/BDOTgeoportal.png|BDOT10k screen from geoprotal.gov.pl]]

Jak położyć swoje łapki na BDOT10k?

GUGIK wyjaśnia samo pobieranie danych tutaj:
https://www.youtube.com/watch?v=7VsYSZxEkqE

BDOT10k jest pobierany w arkuszach zawierających całe powiaty.
W naszym przypadku będziemy potrzebowali danych z jednego powiatu, niestety modyfikacja nie łączy narazie danych z kilku różnych powiatów lub może inaczej z kilku oddzielnych plików zawierających dane z tych samych klas BDOT10k. 

Dane BDOT10k do pobrania na geoportalu (PRG właczony dla łatwiejszej identyfikacji powiatów):
[[/img/geoportalBDOTdata.png|countys BDOT10k data from geoprotal.gov.pl]]

Pliki .xml(gml) dla całego powiatu to max kilkaset MB.
Pełny bardzo dokładny opis BDOT10k można znaleźć tu: https://isap.sejm.gov.pl/isap.nsf/download.xsp/WDU20112791642/O/D20111642-02.pdf

### 1.2. NMT w formacie Arc/INFO ASCII GRID

Czyli Numeryczny Model Terenu w ładnym tekstowo / obrazkowym formacie.
Taki NMT (w formacie GRID) to najprościej mówiąc obrazek wycinka Ziemi, na którym każdy piksel będzie miał kolor zależny od wysokość terenu w tym miejscu.
A trochę mniej prosto i bardziej ogólnie NMT to numeryczna, dyskretna reprezentacja wysokości powierzchni terenu wraz z algorytmem interpolacyjnym umożliwiającym odtworzenie jej kształtu. 

W formie tekstowej prezentuje sie jakoś tak:

[[/img/NMTprzyklad2.png|NMT notepad screen]]

Zaś w obrazkowej:

[[/img/NMTprzyklad.png|NMT screen]]

Jak położyć swoje łapki na NMT?

Podstawowa metoda pobierania zostaje taka sama jak w przypadku BDOT10k.

Niestety NMT pobierany jest w arkuszach o bokach dł. ponad 2km więc by uzupełnić pełen obszar w grze bedziemy potrzebowali kwadratu min. 8x8 arkuszy.

Dane NMT do pobrania na geoportalu (można włączyć PRG dla łatwiejszej identyfikacji obszaru):
[[/img/geoportalNMTdata.png|NMT data from geoprotal.gov.pl]] 

Uwaga pliki .asc są dość duże, dla całego obszaru gry może to być nawet kilka GB.
Jest to lekka przesada, jako że gra przez swoje ograniczenia nigdy nie wykorzysta go w pełni. 
Wysokościowo nie jest tak źle bo 1/64m (1024m/2^16, lepiej niż błąd średni danych), ale samo oczko siatki NMT (GRID) ma 1m, zaś w grze to 16m.
Trochę więcej o NMT i formatach można dowiedzieć się tu: http://www.gugik.gov.pl/pzgik/zamow-dane/numeryczny-model-terenu  

## 2. Import danych

### 2.1. Elementy interfejsu z opisem

Okno gry z widocznymi elementami modyfikacji (w grze)

[[/img/UIgame.png|UI in game]]

Okno gry z widocznymi elementami modyfikacji (w edytorze map)

[[/img/UImapeditor.png|UI in map editor]]

W obu przypadkach w górnej części UI, na lewo od "ćwierkacza" widać szary globus oraz główne okno modyfikacji (widoczne poniżej przycisku). W edytorze map przyciski głównego okna modyfikacji mogą nie wyświetlać się odpowiednio, co widać też na screenie.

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

Dla BDOT10k - "TDB loaded" (w tym przypadku, przy przekroczonej ilości obiektów typu Prop/PropInfo, wcześniej pojawia się też na czerwono ilość obiektów których nie udało się wczytać), oraz podsumowanie wczytywania danych:

[[/img/loadingBDOTF7.png|Loading BDOT log]]

//pozwolę sobie pominąć milczeniem komentarze, które przeoczyłem przy wrzucaniu wersji na Steama -> [to do]


## 3. Dostosowywanie importowanych z BDOT10k obiektów

Pierwotna wersja modyfikacji zawierała model (translacje obiektów z bazy na obiekty gry) uwzględniający pierwsze dwie duże modyfikacje. 
Obecnie część obiektów została zamieniona lub usunięta tak by modyfikacja działała nawet na podstawowej wersji gry.


### 3.1 Dostosowywanie importowanych modeli na przykładzie budynków z klasy BUBD(_A):

By móc zmieniać obiekty wczytywane przez modyfikację, trzeba najpierw wygenerować plik z ustawieniami - uruchomić modyfikację.
Plik z ustawieniami (GMLParserPL.json) powinien pojawić się w folderze `C:\Users\<UserName>\AppData\Local\Colossal Order\Cities_Skylines`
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

**`"BUBD_A_IIPObj":{"272D6779-0D85-2027-E053-CA2BA8C0DDB4":"L1 2x2 Detached06"}`**

każdy kolejny, dodawany w ten sposób do słownika, budynek wystarczy wtedy oddzielić przecinkami: 

`{...,"[IIP]":"[OBIEKT GRY]",...}`


Drugi i jednocześnie największy słownik, to słownik wielokluczowy który pozwala na wczytanie obiektów zgodnie z ich Funkcją Szczegółową, powierzchnią i ilością kondygnacji. 
Jeżeli w słowniku nie będzie obiektu o odpowiedniej ilości pięter lub o odpowiedniej powierzchni modyfikacja postara się przyporządkować najbliższy o odpowiedniej Funkcji Szczegółowej (zaczynając od powierzchni).

[[/img/BUBD_A_MKD.png|BUBD_A_MKD]]

**`"BUBD_A_MKDObj":{"1110.Dj":{"64":{"1":"L1 1x1 Detached",...`**

[[/img/FunSz.png|Funkcja Szczegółowa Budynku]]

W tym przypadku dla domu jednorodzinnego, o powierzchni około 64m2 i o jednej kondygnacji, w grze przypisany będzie obiekt o nazwie "L1 1x1 Detached".
Powierzchnia 64m2 to powierzchnia pojedynczej małej kratki siatki na której wstawiane są budynki, dlatego też dla wszystkich obiekty to jakaś jej wielokrotność.


Trzeci ze słowników przyporządkowuje Funkcjom Szczegółowym niewykorzystanym w poprzednim słowniku odpowiednie obiekty jednak już tylko po ich nazwie.

[[/img/BUBD_A_Fun.png|BUBD_A_Fun]]

**`...,"1211.Rj":"L1 2x2 Shop02",...`**

[[/img/FunSz2.png|Funkcja Szczegółowa Budynku 2]]

W tym przypadku dla restauracji w grze przypisany będzie obiekt o nazwie "L1 2x2 Shop02".


Ostatni ze słowników pozwala wczytywać obiekty jedynie po atrybucie xkod BDOT10k (skrót nazwy klasy + numerek) 
W tym przypadku (klasy BUBD_A) jest to swego rodzaju zabezpieczenie, sprawia że budynki z tej klasy (BUBD_A) zawsze powinny się pojawić, nawet jeżeli przypisany obiekt ma być przez to nieodpowiedni.

[[/img/BUBD_A_Obj.png|BUBD_A_Obj]]

**`...,"BUBD20":"L3 1x1 Detached14",...`**

Przypisuje budynkom o kodzie BUBD20 obiekt "L3 1x1 Detached14". Podsumowując przypisuje ten sam obiekt też dla 20 pozostałych (BUBD01-21)

Po edycji pliku należy go zapisać i podmienić pierwotny, wygenerowany przez modyfikację. Jeśli coś się popsuje, modyfikacja powinna wygenerować nowy plik jeżeli nie będzie go w folderze docelowym.
W klasach mogą występować też inne słowniki, ale główny sposób edycji obiektów pozostaje niezmienny.


## 4. Opis wybranych komponentów i wyjaśnienia

### 4.1 Obecnie wykorzystywane klasy BDOT10k wraz ze schematem słowników i wyjaśnieniami

Niezależnie od tego w jaki sposób obiekt jest reprezentowany w BDOT10k - powierzchnią (A), linią (L) czy punktem (P) - jego reprezentacja w grze może sie znacząco różnić.
Dla przykładu w BDOT10k lasy są reprezentowane powierzchniowo zaś w grze generowane są pojedyncze drzewa (obiekt typu "TreeInfo").

**BUBD_A**

Wczytuje jedynie obiekty gry typu "BuildingInfo"

Słowniki:

BUBD_A_IIPObj - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

BUBD_A_MKDObj - słownik wielokluczowy w formacie `"[Funkcja Szczegółowa Budynku]":{"[Powierzchnia Obiektu w Grze]":{"[Liczba Kondygnacji]":"[Obiekt Gry]"}}`

BUBD_A_FunObj - `"[Funkcja Szczegółowa Budynku]":"[Obiekt Gry]"`

BUBD_A_Obj - `"[xkod]":"[Obiekt Gry]"`


**BUCM_A**

Wczytuje jedynie obiekty gry typu "BuildingInfo"

Słowniki:

BUCM_A_IIPObj - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

BUCM_A_Obj - `"[xkod]":"[Obiekt Gry]"`


**BUHD_L**

Wczytuje obiekty gry typu "NetInfo" oraz "PropInfo"

Słowniki:

BUHD_L_IIPObj_Net - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

BUHD_L_Obj_Net - `"[xkod]":"[Obiekt Gry]"`

BUHD_L_IIPObjSize_Prop - `"[Identyfikator Informacji Przestrzennej]":{"Item1":"[Obiekt Gry]","Item2":"[Długość Obiektu]"}`

BUHD_L_ObjSize_Prop - `"[xkod]":{"Item1":"[Obiekt Gry]","Item2":"[Długość Obiektu]"}`

Jeżeli nie korzystamy z obiektów sieciowych (Net/NetInfo) możemy użyć obiektów typu "Prop/PropInfo" i modyfikacja postara się stworzyć z nich linię, jednakże by wszystko działało musimy podać długość takiego elementu.
Ze względu na zastosowanie krotki (ang. tuple) struktura w pliku .json zawiera też informacje "Item1" i "Item2".


**BUIB_A**

Wczytuje obiekty gry typu "BuildingInfo" oraz "PropInfo"

Słowniki:

BUIB_A_IIPObj_Building - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

BUIB_A_Obj_Building - `"[xkod]":"[Obiekt Gry]"`

BUIB_A_IIPObj_Prop - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

BUIB_A_Obj_Prop - `"[xkod]":"[Obiekt Gry]"`


**BUIB_L**

Wczytuje obiekty gry typu "NetInfo" oraz "PropInfo"

Słowniki:

BUIB_L_IIPObj_Net - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

BUIB_L_Obj_Net - `"[xkod]":"[Obiekt Gry]"`

BUIB_L_IIPObjSize_Prop - `"[Identyfikator Informacji Przestrzennej]":{"Item1":"[Obiekt Gry]","Item2":"[Długość Obiektu]"}`

BUIB_L_ObjSize_Prop - `"[xkod]":{"Item1":"[Obiekt Gry]","Item2":"[Długość Obiektu]"}`

Opis struktury -> BUHD_L


**BUIT_A**

Wczytuje jedynie obiekty gry typu "BuildingInfo"

Słowniki:

BUIT_A_IIPObj - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

BUIT_A_MKDObj - słownik wielokluczowy w formacie `"[xkod]":{"[Powierzchnia Obiektu w Grze]":"[Obiekt Gry]"}`

BUIT_A_Obj - `"[xkod]":"[Obiekt Gry]"`

W tym przypadku w słowniku wielokluczowym pominięto wysokość obiektu jako, że najczęściej występujące stacje benzynowe zazwyczaj są budynkami jednokondygnacyjnymi.


**BUIT_P**

Wczytuje obiekty gry typu "BuildingInfo" oraz "PropInfo"

Słowniki:

BUIT_P_IIPObj_Building - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

BUIT_P_Obj_Building - `"[xkod]":"[Obiekt Gry]"`

BUIT_P_IIPObj_Prop - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

BUIT_P_Obj_Prop - `"[xkod]":"[Obiekt Gry]"`


**BUSP_A**

Wczytuje jedynie obiekty gry typu "BuildingInfo"

Słowniki:

BUSP_A_IIPObj - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

BUSP_A_Obj - `"[xkod]":"[Obiekt Gry]"`


**BUSP_L**

Wczytuje jedynie obiekty gry typu "NetInfo"

Słowniki:

BUSP_L_IIPObj - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

BUSP_L_Obj - `"[xkod]":"[Obiekt Gry]"`


**BUTR_L**

Wczytuje obiekty gry typu "NetInfo" oraz "PropInfo"

Słowniki:

BUTR_L_IIPObj_Net - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

BUTR_L_Obj_Net - `"[xkod]":"[Obiekt Gry]"`

BUTR_L_IIPObjSize_Prop - `"[Identyfikator Informacji Przestrzennej]":{"Item1":"[Obiekt Gry]","Item2":"[Długość Obiektu]"}`

BUTR_L_ObjSize_Prop - `"[xkod]":{"Item1":"[Obiekt Gry]","Item2":"[Długość Obiektu]"}`

Opis struktury -> BUHD_L


**BUTR_P**

Wczytuje obiekty gry typu "BuildingInfo" oraz "PropInfo"

Słowniki:

BUTR_P_IIPObj_Building - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

BUTR_P_Obj_Building - `"[xkod]":"[Obiekt Gry]"`

BUTR_P_IIPObj_Prop - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

BUTR_P_Obj_Prop - `"[xkod]":"[Obiekt Gry]"`


**BUUO_L**

Wczytuje obiekty gry typu "NetInfo" oraz "PropInfo"

Słowniki:

BUUO_L_IIPObj_Net - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

BUUO_L_Obj_Net - `"[xkod]":"[Obiekt Gry]"`

BUUO_L_IIPObjSize_Prop - `"[Identyfikator Informacji Przestrzennej]":{"Item1":"[Obiekt Gry]","Item2":"[Długość Obiektu]"}`

BUUO_L_ObjSize_Prop - `"[xkod]":{"Item1":"[Obiekt Gry]","Item2":"[Długość Obiektu]"}`

Opis struktury -> BUHD_L


**BUWT_A**

Wczytuje obiekty gry typu "BuildingInfo" oraz "PropInfo"

Słowniki:

BUWT_A_IIPObj_Building - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

BUWT_A_Obj_Building - `"[xkod]":"[Obiekt Gry]"`

BUWT_A_IIPObj_Prop - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

BUWT_A_Obj_Prop - `"[xkod]":"[Obiekt Gry]"`


**BUWT_P**

Wczytuje obiekty gry typu "BuildingInfo" oraz "PropInfo"

Słowniki:

BUWT_P_IIPObj_Building - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

BUWT_P_Obj_Building - `"[xkod]":"[Obiekt Gry]"`

BUWT_P_IIPObj_Prop - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

BUWT_P_Obj_Prop - `"[xkod]":"[Obiekt Gry]"`


**BUZT_A**

Wczytuje jedynie obiekty gry typu "BuildingInfo"

Słowniki:

BUZT_A_IIPObj - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

BUZT_A_Obj - `"[xkod]":"[Obiekt Gry]"`


**BUZT_P**

Wczytuje obiekty gry typu "BuildingInfo" oraz "PropInfo"

Słowniki:

BUZT_P_IIPObj_Building - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

BUZT_P_Obj_Building - `"[xkod]":"[Obiekt Gry]"`

BUZT_P_IIPObj_Prop - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

BUZT_P_Obj_Prop - `"[xkod]":"[Obiekt Gry]"`


**OIKM_A**

Wczytuje obiekty gry typu "BuildingInfo" oraz "PropInfo"

Słowniki:

OIKM_A_IIPObj_Building - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

OIKM_A_Obj_Building - `"[xkod]":"[Obiekt Gry]"`

OIKM_A_IIPObj_Prop - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

OIKM_A_Obj_Prop - `"[xkod]":"[Obiekt Gry]"`


**OIKM_L**

Wczytuje obiekty gry typu "NetInfo" oraz "PropInfo"

Słowniki:

OIKM_L_IIPObj_Net - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

OIKM_L_Obj_Net - `"[xkod]":"[Obiekt Gry]"`

OIKM_L_IIPObjSize_Prop - `"[Identyfikator Informacji Przestrzennej]":{"Item1":"[Obiekt Gry]","Item2":"[Długość Obiektu]"}`

OIKM_L_ObjSize_Prop - `"[xkod]":{"Item1":"[Obiekt Gry]","Item2":"[Długość Obiektu]"}`

Opis struktury -> BUHD_L


**OIKM_P**

Wczytuje obiekty gry typu "BuildingInfo" oraz "PropInfo"

Słowniki:

OIKM_P_IIPObj_Building - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

OIKM_P_Obj_Building - `"[xkod]":"[Obiekt Gry]"`

OIKM_P_IIPObj_Prop - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

OIKM_P_Obj_Prop - `"[xkod]":"[Obiekt Gry]"`


**OIMK_A**

Tworzy źródła wody na terenach mokradeł w siatce 100m

Lista:

OIMK_A_FlowInOut - `[[flow],[outputRate],[inputRate]]`

Lista trzech liczb całkowitych opisujących parametry "flow", "outputRate" i "inputRate" pojedynczego źródła.


**OIOR_A**

Wczytuje obiekty gry typu "BuildingInfo" oraz "PropInfo"

Słowniki:

OIOR_A_IIPObj_Building - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

OIOR_A_Obj_Building - `"[xkod]":"[Obiekt Gry]"`

OIOR_A_IIPObj_Prop - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

OIOR_A_Obj_Prop - `"[xkod]":"[Obiekt Gry]"`


**OIOR_L**

Wczytuje obiekty gry typu "NetInfo" oraz "PropInfo"

Słowniki:

OIOR_L_IIPObj_Net - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

OIOR_L_Obj_Net - `"[xkod]":"[Obiekt Gry]"`

OIOR_L_IIPObjSize_Prop - `"[Identyfikator Informacji Przestrzennej]":{"Item1":"[Obiekt Gry]","Item2":"[Długość Obiektu]"}`

OIOR_L_ObjSize_Prop - `"[xkod]":{"Item1":"[Obiekt Gry]","Item2":"[Długość Obiektu]"}`

Opis struktury -> BUHD_L


**OIOR_P**

Wczytuje obiekty gry typu "BuildingInfo" oraz "PropInfo"

Słowniki:

OIOR_P_IIPObj_Building - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

OIOR_P_Obj_Building - `"[xkod]":"[Obiekt Gry]"`

OIOR_P_IIPObj_Prop - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

OIOR_P_Obj_Prop - `"[xkod]":"[Obiekt Gry]"`


**OIPR_L**

Wczytuje obiekty gry typu "NetInfo", "PropInfo" oraz "TreeInfo"

Słowniki:

OIOR_L_IIPObj_Net - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

OIOR_L_Obj_Net - `"[xkod]":"[Obiekt Gry]"`

OIOR_L_IIPObjSize_Prop - `"[Identyfikator Informacji Przestrzennej]":{"Item1":"[Obiekt Gry]","Item2":"[Długość Obiektu]"}`

OIOR_L_ObjSize_Prop - `"[xkod]":{"Item1":"[Obiekt Gry]","Item2":"[Długość Obiektu]"}`

OIOR_L_IIPObjSize_Tree - `"[Identyfikator Informacji Przestrzennej]":{"Item1":"[Obiekt Gry]","Item2":"[Długość Obiektu]"}`

OIOR_L_ObjSize_Tree - `"[xkod]":{"Item1":"[Obiekt Gry]","Item2":"[Długość Obiektu]"}`

Opis struktury -> BUHD_L
W tym przypadku wielkość obiektu może opisywać też odstęp między drzewami


**OIPR_P**

Względnie skomplikowana klasa, wczytuje obiekty gry typu "BuildingInfo", "PropInfo", "TreeInfo" a także źródła.

Słowniki:

OIPR_P_IIPObj_Building - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

OIPR_P_Obj_Building - `"[xkod]":"[Obiekt Gry]"`

OIPR_P_IIPObj_Prop - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

OIPR_P_Obj_Prop - `"[xkod]":"[Obiekt Gry]"`

OIPR_P_IIPObj_Tree - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

OIPR_P_Obj_Tree - `"[xkod]":"[Obiekt Gry]"`

OIPR_P_IIPFlowInOut - `"[Identyfikator Informacji Przestrzennej]":[[flow],[outputRate],[inputRate]]`

OIPR_P_ObjFlowInOut - `"[xkod]":[[flow],[outputRate],[inputRate]]`

Opis struktury z "FlowInOut" -> OIMK_A


**OISZ_A**

Wczytuje jedynie obiekty gry typu "TreeInfo"

Słowniki:

OISZ_A_IIPObj - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

OISZ_A_Obj - `"[xkod]":"[Obiekt Gry]"`


**PTGN_A**

Wczytuje jedynie obiekty gry typu "Resource"

Słowniki:

PTGN_A_IIPObj - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

PTGN_A_Obj - `"[xkod]":"[Obiekt Gry]"`


**PTLZ_A**

Wczytuje jedynie obiekty gry typu "TreeInfo"

Słowniki:

PTLZ_A_IIPObj - (cały np. las będzie reprezentowany identycznym drzewem) `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

PTLZ_A_SpeciesObj - `"[Skrót Gatunku z BDOT10k]":"[Obiekt Gry]"`

PTLZ_A_Obj - `"[xkod]":"[Obiekt Gry]"`

PTLZ_A_GridSize - `"[xkod]":[Odstęp (jako liczba zmiennoprzecinkowa np. 30.0)]`

Ostatni słownik pozwala na ustalenie rozstawu pomiędzy drzewami zależnie od tego czy jest to las (PTLZ01), zagajnik (PTLZ02) czy zadrzewienie (PTLZ03).


**PTNZ_A**

Wczytuje obiekty typu "PropInfo" na siatce o rozstawie 12m.
Średnie rozwiązanie wymaga poprawek, lub przynajmniej przekazania kontroli nad oczkiem siatki.

PTNZ_A_IIPObj - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

PTNZ_A_Obj - `"[xkod]":"[Obiekt Gry]"`


**PTPL_A**

Wczytuje jedynie obiekty gry typu "Resource"
Nie działa idealnie, nadal to tylko półśrodek który "maluje" place

Słowniki:

PTGN_A_IIPObj - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

PTGN_A_Obj - `"[xkod]":"[Obiekt Gry]"`


**PTRK_A**

Wczytuje jedynie obiekty gry typu "TreeInfo" na siatce 15m

Słowniki:

PTRK_A_IIPObj - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

PTRK_A_Obj - `"[xkod]":"[Obiekt Gry]"`


**PTSO_A**

Wczytuje jedynie obiekty gry typu "BuildingInfo"

Słowniki:

PTSO_A_IIPObj - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

PTSO_A_Obj - `"[xkod]":"[Obiekt Gry]"`


**PTTR_A**

Wczytuje jedynie obiekty gry typu "Resource"
Obecnie nie wczytuje trawy, jako że jest ona domyślnym terenem w grze, a jedynie dodaje żyzny teren na obszarach rolnych.

Słowniki:

PTTR_A_IIPObj - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

PTTR_A_Obj - `"[xkod]":"[Obiekt Gry]"`


**PTUT_A**

Kolejna względnie skomplikowana klasa, odpowiada za wczytywanie obiektów typu "BuildingInfo", "PropInfo" i "TreeInfo" wraz z oczkami siatek dla ostatnich dwóch.

Słowniki:

PTUT_A_IIPObj_Building - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

PTUT_A_Obj_Building - `"[xkod]":"[Obiekt Gry]"`

PTUT_A_IIPObj_Prop - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

PTUT_A_Obj_Prop - `"[xkod]":"[Obiekt Gry]"`

PTUT_A_IIPObj_PropGridSize - `"[Identyfikator Informacji Przestrzennej]":{"Item1":"[Obiekt Gry]","Item2":"[Wielkość Oczka Siatki]"}`

PTUT_A_SpeciesObj_PropGridSize - `"[Skrót Gatunku z BDOT10k]":{"Item1":"[Obiekt Gry]","Item2":"[Wielkość Oczka Siatki]"}`

PTUT_A_Obj_PropGridSize - `"[xkod]":{"Item1":"[Obiekt Gry]","Item2":"[Wielkość Oczka Siatki]"}`

PTUT_A_IIPObj_TreeGridSize - `"[Identyfikator Informacji Przestrzennej]":{"Item1":"[Obiekt Gry]","Item2":"[Wielkość Oczka Siatki]"}`

PTUT_A_SpeciesObj_TreeGridSize - `"[Skrót Gatunku z BDOT10k]":{"Item1":"[Obiekt Gry]","Item2":"[Wielkość Oczka Siatki]"}`

PTUT_A_Obj_TreeGridSize - `"[xkod]":{"Item1":"[Obiekt Gry]","Item2":"[Wielkość Oczka Siatki]"}`


**PTWP_A**

Tworzy źródła wody na terenach wód powierzchniowych w siatce 25m

Lista:

PTWP_A_FlowInOut - `[[flow],[outputRate],[inputRate]]`

Opis struktury -> OIMK_A


**PTWZ_A**

Wczytuje jedynie obiekty gry typu "Resource"

Słowniki:

PTWZ_A_IIPObj - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

PTWZ_A_Obj - `"[xkod]":"[Obiekt Gry]"`


**SKJZ_L**

Wczytuje jedynie obiekty gry typu "NetInfo"

Słowniki:

SKJZ_L_IIPObj - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

SKJZ_L_MKDObj - `"[Liczba Pasów]":{"[Skrót Materiał Nawierzchni]":"[Obiekt Gry]"}`

SKJZ_L_Obj - `"[xkod]":"[Obiekt Gry]"`

Jako że w grze nie interesuje nas zbytnio sama kategoria drogi, to właśnie za pomocą liczby pasów i materiału nawierzchni jesteśmy w stanie dość dobrze określić obiekt w grze.


**SKRP_L**

Wczytuje jedynie obiekty gry typu "NetInfo"

Słowniki:

SKRP_L_IIPObj - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

SKRP_L_BikesPavement - słownik w słowniku `"[Skrót Dopuszczalny Ruch Rowerowy?]":{"[Skrót Materiał Nawierzchni]":"[Obiekt Gry]"}`

SKRP_L_Obj - `"[xkod]":"[Obiekt Gry]"`

Przed pozbyciem się rzeczy z dodatków w słowniku tym znajdowały się też ścieżki rowerowe.


**SKTR_L**

Wczytuje jedynie obiekty gry typu "NetInfo"

Słowniki:

SKTR_L_IIPObj - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

SKTR_L_Obj - `"[xkod]":"[Obiekt Gry]"`

Nie testowano


**SULN_L**

Wczytuje jedynie obiekty gry typu "NetInfo"

Słowniki:

SULN_L_IIPObj - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

SULN_L_Obj - `"[xkod]":"[Obiekt Gry]"`

Obecnie wczytywane są jedynie linie wysokiego i najwyższego napięcia


**SUPR_L**

Wczytuje jedynie obiekty gry typu "NetInfo"

Słowniki:

SUPR_L_IIPObj - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

SUPR_L_Obj - `"[xkod]":"[Obiekt Gry]"`


**SWKN_L**

Wczytuje jedynie obiekty gry typu "NetInfo"

Słowniki:

SWKN_L_IIPObj - `"[Identyfikator Informacji Przestrzennej]":"[Obiekt Gry]"`

SWKN_L_Obj - `"[xkod]":"[Obiekt Gry]"`


### 4.2 Obracanie obiektów

Większość obiektów wstawianych przez modyfikację (i wszystkie budynki) stara obrócić się przodem do najbliższej drogi lub jej przedłużenia, a dokładniej do obiektów sieciowych wstawianych z klasy SKJZ_L.
Jeżeli drogi nie wczytają się lub jeśli wyłączy się importowanie tej klasy obiekty nie będą miały punktu odniesienia i nie obrócą się.

W przypadku linii wysokiego napięcia najpierw wstawiana jest sama linia (z SULN_L) a potem obiekty reprezentujące słupy. 
W tym przypadku obracają się one pod katem 90 stopni do linii, jeżeli takowa istnieje.

Technicznie rozwiązane jest to w prosty sposób - modyfikacja na czas trwania przechowuje tworzone segmenty sieci dróg / sieci elektrycznej, a przy wstawianiu obiektów wyszukuje najbliższy z segmentów. 


### 4.3 Inne

W obecnej wersji kilka elementów nie pozwala użytkownikowi na zmiany.
Należą do nich np. oczka niektórych siatek, czy parametry Redukcji Douglas'a-Peucker'a
W przyszłości (jeżeli będzie taka konieczność) możliwe będzie przekazanie parametrów do edycji.

Większość klas importowana jest za pomocą jednego lub dwóch rodzajów obiektów gry.
Może to stwarzać problemy przy większych zmianach w importowanych obiektach np. gdybyśmy chcieli wstawić obiekt liniowy za budynek.


### 4.4 Obecny model (wszystkie przypisane obiekty z wyjaśnieniami) [to do]
