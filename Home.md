# <img width="25" alt="" src="https://github.com/filipbiernat/HowAreYou/blob/master/app/src/main/res/mipmap-mdpi/ic_launcher_round.png"> HowAreYou
Rozpoznawanie emocji · Java/Android+AWARE · Filip Biernat

https://github.com/filipbiernat/HowAreYou_plugin

## Cel

### Zastosowania
Wyobraźmy sobie świat, w którym maszyna potrafi rozpoznawać emocje. Po ciężkim dniu wchodzimy do domu, a z zestawu stereo wybrzmiewa już muzyka adekwatna do naszego nastroju. Uruchamiamy grę wideo, a jej algorytm potrafi rozpoznać, jak reagujemy na kolejne wyzwania. Chcemy poszerzyć horyzonty – inteligentny system e-learningowy prowadzi nas w dokładnie takim tempie, jakiego potrzebujemy. Kiedy jesteśmy przybici jesienną aurą, strona, która wyświetla nam reklamę, nie proponuje zakupu trampoliny, ale [ciepłe bambosze USB](https://www.godstoys.pl/grzejace-kapcie-usb). A gdy, nie daj Boże, przytrafia nam się nieszczęście, system awaryjny wzywa pomoc, której udaje się zdążyć na czas.

### Dane wejściowe
Ale w jaki sposób mamy przekazywać swoje emocje do aplikacji? Komputer ma mikrofon, klawiaturę i myszkę, które można wykorzystywać do przekazywania mu informacji. Problem w tym, że nie zawsze jesteśmy przy komputerze i że nie zawsze wystarczy mikrofon, klawiatura i myszka. Na szczęście jest urządzenie, które współczesny człowiek ma niemal zawsze przy sobie – telefon komórkowy. 

Niestety jego możliwości poznawcze są ograniczone. Telefon potrafi odczytać położenie za pomocą żyroskopu, czy tekst za pomocą dotykowej klawiatury. Idea _HowAreYou_ polega na tym, żeby te ograniczone sygnały połączyć i za ich pomocą odczytać nastrój użytkownika. Smartfon może też zrobić zdjęcie kamerą – za pomocą fotografii już teraz można całkiem dokładnie określić nastrój użytkownika. Można też zapytać użytkownika telefonu – jeżeli nie nadużyjemy tego rozwiązania, stwarza ono szeroki wachlarz możliwości.

### Gromadzenie danych
Celem _HowAreYou_ jest zbieranie dużej ilości danych – zarówno zrozumiałych (czyli takich, które system potrafi odczytać), jak i niezrozumiałych. Dzięki bazie, która powstanie, przyszłe aplikacje będą mogły bezinwazyjnie odczytywać nastrój użytkownika.

<img width="350" alt="" src="https://github.com/filipbiernat/HowAreYou/blob/master/doc/res/scheme1.png"> 

### Ryzyko
Projektowanie tej aplikacji jest zadaniem niezwykle delikatnym. Człowiek, co naturalne, lubi strzec swojej prywatności. Zrezygnuje, jeżeli będzie nieustannie niepokojony, albo poczuje, że traci kontrolę nad danymi, które trafiają do bazy. Konieczne jest zaprojektowanie takiego systemu, który da użytkownikowi możliwość wyboru i pewność, że treści, które udostępnia są przez niego kontrolowane i całkowicie bezpieczne.
 
## Realizacja

### Minimalizm
Jednym z kluczowych założeń przy tworzeniu aplikacji do gromadzenia danych jest nieinwazyjność. Należy pamiętać, że założeniem programu jest nieustanne działanie w tle. Nie może więc on zużywać dużej ilości zasobów (RAM, CPU), ani także odwracać uwagi użytkownika od jego normalnych czynności. 

Sam rdzeń _HowAreYou_ działa jako usługa. W sposób namacalny o działaniu aplikacji przypomina jedynie ikona na pasku powiadomień i komunikaty wyświetlane w postaci notyfikacji lub wiadomości typu _Toast_.

<img width="350" alt="" src="https://github.com/filipbiernat/HowAreYou/blob/master/doc/res/screen-home.png"> 

### Interfejs użytkownika
Zastosowany interfejs użytkownika różni się znacznie od aktywności systemu Android, do których jesteśmy przyzwyczajeni. W celu sterowania aplikacją wykorzystano powiadomienia. _HowAreYou_ implementuje nowatorski system generycznych powiadomień zaprojektowany w taki sposób, aby rozbudowanie systemu o kolejny element było jedynie formalnością. W praktyce sprowadza się to do zaimplementowania prostych metod z interfejsu powiadomienia _INotification_ i interfejsu BroadcastReceivera _INotificationActionReceiver_ oraz zarejestrowania receivera.

<img width="350" alt="" src="https://github.com/filipbiernat/HowAreYou/blob/master/doc/res/screen-leave.png"> 

### Kontrola treści
Działanie aplikacji gromadzącej dane, nawet w celach naukowych, może być niepokojące dla użytkownika. Konieczne jest więc przekazanie człowiekowi kontroli nad tym, jak ma działać aplikacja w jego smartfonie. Na chwilę obecną użytkownik ma możliwość wyłączenia skanowania – dane przestają wtedy być gromadzone – oraz wyłączenia transferu danych  – wówczas aplikacja nie przekazuje informacji do zewnętrznego serwera.

<img width="350" alt="" src="https://github.com/filipbiernat/HowAreYou/blob/master/doc/res/screen-settings.png"> 

### Fotografowanie w tle
W dwudziestym pierwszym wydaniu systemu Android, Google udostępniło deweloperom narzędzie, które pozwala kontrolować dostępne w smartfonie aparaty – _android.hardware.camera2_ API. Zaimplementowany w _HowAreYou_ pakiet _camera_ jest odpowiedzialny za wszytkie czynności potrzebne do wykonania zdjęcia „w tle”, to znaczy automatycznie, bez konieczności podglądu użytkownika, odpowiednim aparatem. Na chwilę obecną przyjęto rozwiązanie, że pojedyncze zdjęcie jest wykonywane w momencie, kiedy użytkownik raportuje swój nastrój.

<img width="350" alt="" src="https://github.com/filipbiernat/HowAreYou/blob/master/doc/res/screen-asking.png"> 

### Transfer danych

Ponieważ celem aplikacji jest gromadzenie danych, konieczne jest miejsce, gdzie takie dane będę przechowywane. W realizacji zadania wykorzystano zasoby serwera i bazy MySQL przeznaczone dla studentów Akademii Górniczo-Hutniczej.

Pakiet _server_ aplikacji mobilnej, która jest klientem serwera odpowiada za realizację zapytania POST i tym samym przesłanie informacji wraz z fotografią, a skrypt PHP po stronie serwera za odebranie treści, wypełnienie tablicy danych, zalogowanie zdarzenia oraz umieszczenie zdjęcia w ukrytym katalogu na stronie http://student.agh.edu.pl/~fbierna.

Na obecnym etapie realizacji zadania użytkownik jest odpytywany o nastrój przy każdym odblokowaniu telefonu. Może też dobrowolnie zaraportować nastrój wybierając przycisk „Jak się czujesz?”

<img width="350" alt="" src="https://github.com/filipbiernat/HowAreYou/blob/master/doc/res/screen-working.png"> 

## Uruchomienie

W celu uruchomienia aplikacji konieczne będzie pobranie pliku [apk](https://github.com/filipbiernat/HowAreYou/blob/master/release/HowAreYou.apk) z repozytorium i przesłanie go na telefon komórkowy. Plik instalatora należy uruchomić w menedżerze plików. Może być konieczne zaakceptowanie opcji systemowej instalowania aplikacji z nieznanych źródeł.

## Wyzwania
* Kolejnym krokiem w rozwoju aplikacji będzie jej zintegrowanie z interfejsem API do rozpoznawania twarzy, który jest dostarczany przez firmę Microsoft. API jest kompatybilne z systemem Android i pozwala na oszacowanie na podstawie zdjęcia twarzy emocji takich jak: złość, pogarda, obrzydzenie, strach, szczęście, obojętność, smutek i zaskoczenie. To zadanie zakończy etap gromadzenia informacji zrozumiałych dla maszyny.

* W nieco dalszej perspektywie jest zbieranie informacji dotychczas nieczytelnych dla urządzenia takich jak sposób wykorzystywania klawiatury czy sposób trzymania smartfona. W realizacji posłużę się materiałami dostępnymi w [tej](https://www.dropbox.com/s/x6ufx3wezvma6s9/smartphone-usage-and-emotions.zip?dl=0) lokalizacji.

## Podsumowanie i wnioski

* Odczytywanie emocji przez urządzenia może przyczynić się do polepszenia jakości życia w kategoriach: rozrywki, nauki, pracy, marketingu, bezpieczeństwa i wielu innych.

* Smartfon, jako urządzenie, które zawsze jest pod ręką, nadaje się bardzo dobrze do monitorowania nastroju użytkownika.

* Na dłuższą metę nagrywanie dźwięku, robienie zdjęć, czy odpytywanie użytkownika nie ma racji bytu. Konieczne jest wprowadzenie nowych metod rozpoznawania nastroju, najlepiej przez wykorzystanie istniejących sposobów akwizycji danych.

* Dane z dotychczas zrozumiałych i niezrozumiałych dla maszyny źródeł są skorelowane. Przez czasową akwizycję informacji z jednej i drugiej kategorii u wielu ludzi można stworzyć bazę, dzięki której w przyszłości rozpoznawanie nastroju nie będzie dla użytkownika w żaden sposób uciążliwe.

* Konieczna jest aplikacja do gromadzenia danych. Musi być bezpieczna, lekka, nieuciążliwa, prosta i intuicyjna. Musi dawać użytkownikowi kontrolę nad treściami i przesyłać zgromadzone informacje do bazy dostępnej na serwerze.

* System Android pozwala deweloperom na skuteczną implementację: usługi jako rdzenia aplikacji, generycznego GUI opartego na powiadomieniach, mechanizmu automatycznej obsługi kamery bez ingerencji użytkownika, transferu danych w kierunku serwera czy odpowiedniego reagowania na zdarzenia takie jak odblokowanie ekranu, wykonanie zdjęcia, wybór przycisku powiadomienia, zmiana opcji.

## ~Bibliografia~ Śmieszny obrazek

[<img width="600" alt="" src="https://scontent-frt3-2.xx.fbcdn.net/v/t1.0-9/40685401_1011717788988612_6119869114472202240_n.jpg?_nc_cat=0&oh=91f16d3da28fed3ab7afea28410e1366&oe=5C18A038"> ](https://www.amazon.com/Mommy-Why-There-Server-House/dp/160530641X)
