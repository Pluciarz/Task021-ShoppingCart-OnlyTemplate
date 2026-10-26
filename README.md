# Task 021 - ShoppingCart
Zadanie składa się z trzech części. Zadanie pierwsze oraz trzecie należy wykonać w języku C#. Zadanie drugie należy wykonać w technologii React lub Angular.

## Część I - Aplikacja konsolowa
Korzystając z mechanizmów programowania obiektowego zaprojektuj część logiki systemu koszyka produktów w sklepie internetowym. Zaimplementuj aplikację zawierającą klasy modelujące produkt w sklepie oraz koszyk zakupowy.

### Założenia:
- aplikacja wykonana w języku C#,
- klasa produktu:
    - zawiera jeden konstruktor przyjmujący dwa parametry - nazwę oraz cenę,
    - zawiera dwie publiczne do odczytu właściwości (nazwa oraz cena), które są możliwe do ustawienia wyłącznie podczas inicjalizacji obiektu,
    - wprowadzenie nazwy produktu, która jest pusta bądź składa się wyłącznie z spacji powoduje błąd,
    - wprowadzenie ceny produktu, która jest ujemna powoduje błąd,
- klasa koszyka zakupowego:
    - zawiera pole, będące listą produktów, dostępną wyłącznie z wnętrza klasy oraz z klas dziedziczących,
    - zwiera metody umożliwiające dodawanie i usuwanie produktów z koszyka, przyjmujące dokładnie jeden argument z typem reprezentującym produkt,
    - zawiera metodę zwracającą kopię listy z wszystkimi produktami z koszyka,
    - zawiera metodę pozwalającą usunąć wszystkie produkty z koszyka,
    - zawiera metodę pozwalającą policzyć koszt wszystkich artykułów w koszyku:
        - przyjmującą argument z wartością domyślną 0, będącą kwotą rabatu z możliwymi wartościami [0; 1),
        - jeżeli wartość zniżki wykracza poza zakres, metoda powoduje wystąpienie błędu,
        - wynik zwracany przez metodę powinien być zaokrąglony do dwóch miejsc po przecinku.

Założenia aplikacji:
- użytkownik w pętli wprowadza z klawiatury kolejne produkty, które są dodawane do koszyka:
    - po wprowadzeniu danych danego produktu, aplikacja pyta się użytkownika, czy chce wprowadzić kolejny produkt:
        - jeżeli użytkownik wciśnie literkę 't' lub 'T', aplikacja pozwala wprowadzić kolejny produkt,
        - jeżeli użytkownik poda inny znak, aplikacja przestaje wczytywać kolejne produkty z klawiatury,
        - wybór użytkownika nie wymaga zatwierdzenia klawiszem enter,
    - po zakończeniu wprowadzania produktów, ekran aplikacji powinien zostać wyczyszczony, a następnie:
        - wyświetlona zostaje lista wszystkich produktów, razem z ich ceną
        - aplikacja prosi użytkownika o wprowadzenie rabatu dla danego koszyka, z informacją w jakiej formie powinien być wprowadzony,
        - po wprowadzeniu rabatu i zatwierdzeniu go przyciskiem enter, aplikacja pokazuje komunikat "Całkowita cena" razem z wartością koszyka po zastosowaniu rabatu,
- zastosowane znaczące, angielskie lub polskie nazewnictwo zmiennych i funkcji,
- kod zapisany czytelnie, z zachowaniem zasad czystego formatowania kodu.

Wykonaj zrzuty ekranu dokumentujące wykonanie programu w konsoli. Zrzuty ekranu powinny obejmować cały obszar ekranu, z widocznym paskiem zadań oraz środowiskiem programistycznym. Liczba zrzutów ekranu powinna odpowiadać wszystkim możliwym interakcjom użytkownika z programem. Zrzuty ekranu zapisz w folderze konsolowa pod nazwami konsola1.png, konsola2.png, itd.

## Część II - Apliacja Web
Z zastosowaniem dostępnego na stanowisku egzaminacyjnym frameworka Angular lub biblioteki React.js wykonaj aplikację internetową typu front-end. Aplikacja jest uproszczoną symulacją sklepu internetowego. Działanie aplikacji przedstawiono na ilustracjach 1, 2, 3. W zależności od zastosowanego narzędzia wygląd aplikacji może nieznacznie się różnić. Do zadania dołączone jest archiwum zip `materialy.zip`, z materiałami do wykonania zadania zabezpieczone hasłem: `x*cL0`

![Ilustracja 1. Stan początkowy aplikacji React](.github/assets/image1.png)
*Ilustracja 1. Stan początkowy aplikacji React*

![Ilustracja 2. Stan po dodaniu przedmiotów do koszyka](.github/assets/image2.png)
*Ilustracja 2. Stan po dodaniu przedmiotów do koszyka*

![Ilustracja 3. Stan po zatwierdzeniu zakupów](.github/assets/image3.png)
*Ilustracja 3. Stan po zatwierdzeniu zakupów*

Założenia aplikacji: 
- Aplikacja składa się z jednego komponentu.
- Do zrobienia aplikacji należy użyć zdjęć oraz danych z pliku .json wypakowanych z archiwum
- Plik .json zawiera listę produktów, każdy produkt zawiera:
    - nazwę
    - cenę
    - nazwę pliku z zdjęciem
- Komponent składa się z trzech bloków
- Elementy bloku pierwszego:
    - Wyświetla w pętli produkty, składające się z:
        - Nagłówku trzeciego stopnia z nazwą produktu
        - Zdjęcia produkty
        - Przycisków zwiększających/zmniejszających ilość produktów w koszyku oraz odpowiednio 
        - napisu z ilością produktów w koszyku
    - Przyciski + i - są ostylowane na niebiesko za sprawą odpowiedniej klasy biblioteki Bootstrap
    - Produkty są wyświetlane jeden obok drugiego jak na ilustracji
- Elementy bloku drugiego:
    - Nagłówek pierwszego stopnia z wartością koszyka 
    - Przycisku który czyści koszyk
    - Przycisku dokonania zakupu
    - Przyciski są ostylowane za sprawą odpowiedniej klasy biblioteki Bootstrap
- Blok trzeci wyświetla się warunkowo po tym jak użytkownik dokonał zakupu i wartość koszyka wynosi więcej niż 0
- Elementy bloku trzeciego:
    - Nagłówek pierwszego stopnia z tekstem
    - Paragraf z łącznym kosztem zakupów
    - Przycisk który zeruje koszyk oraz cofa do strony głównej
    - Przycisk jest ostylowany za sprawą odpowiedniej klasy biblioteki Bootstrap

Kod aplikacji powinien być zapisany czytelnie, z zachowaniem zasad czystego formatowania, należy stosować znaczące nazewnictwo, polskie albo angielskie. 

Wykonaj zrzuty ekranowe dokumentujące wszystkie stany aplikacji od razu po odpaleniu, po zwiększeniu ilości produktów w koszyku oraz widoku po zakończeniu zakupów. Zrzuty zapisz w folderze mobilna pod nazwami strona1.png, strona2.png, strona3.png. Wszystkie zrzuty muszą zawierać cały obszar ekranu z paskiem zadań i środowiskiem programistycznym.

## Część III - Testy jednostkowe
Wykonaj testy jednostkowe aplikacji konsolwej - metod w klasie produktu oraz w klasie z koszykiem. Do napisania testów wykorzystaj bibliotekę do testów jednostkowych dostępną na stanowisku egzaminacyjnym dla języka programowania, w którym zostały napisane klasy produktu oraz koszyka. W testach jednostkowych należy roważyć następujące przypadki testowe:
- klasa produktu:
    - czy działa tworzenie nowej klasy produktu,
    - czy w przypadku wprowadzenia niepoprawnych danych, klasa zgłasza błąd (*test na każde założenie walidacji z pierwszego zadania*),
- klasa koszyka:
    - czy działa dodawanie produktu do koszyka,
    - czy działa usuwanie produktu z koszyka,
    - czy działa czyszczenie koszyka,
    - czy klasa poprawnie zwraca wartość koszyka bez podawania rabatu,
    - czy klasa poprawnie zwraca wartość koszyka z uwzględnieniem rabatu,
    - czy w przypadku wprowadzenia nieprawidłowego rabatu klasa wyrzuca błąd.

W testach nazwy metod testujących należy dobrać tak, aby wyrażały cel danego testu. Nazwy metod należy zapisać zgodnie z konwencją nazewnictwa w danym języku programowania. Każdy przypadek testowy powinien być sprawdzany oddzielną metodą. Pamiętaj o uwzględnieniu przypadków granicznych (jeżeli takie są) w testach.

Po napisaniu metod testujących uruchom wszystkie metody. Wykonaj zrzuty ekranu dokumentujące uruchomienie testów, zrzuty zapisz w katalogu testy pod nazwami test1.png, test2.png, itd. Na zrzutach powinny być widoczne wyniki działania metod testujących. Zrzuty ekranu powinny obejmować cały obszar ekranu, z widocznym paskiem zadań oraz środowiskiem programistycznym.

Utwórz plik tekstowy z dokumentacją i nazwij go egzamin. Dokument powinien zawierać informacje o narzędziach wykorzystanych na egzaminie:
- Nazwę systemu operacyjnego
- Nazwy środowisk programistycznych
- Nazwę emulatora dla aplikacji mobilnej
- Nazwy języków programowania

**Ocenie podlegać będą 4 rezultaty:**
- implementacja, kompilacja, uruchomienie programów,
- aplikacja konsolowa,
- aplikacja webowa,
- testy aplikacji.