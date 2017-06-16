# Bluetooth
Bluetooth jest jedną z najważniejszych opcji w grze. Tak na prawdę z perspektywy gameplayu najistotniejszą. Pozwala na rozgrywkę multiplayer z innymi graczami. RandomLogic istotnie oparta jest głównie na rozgrywce wieloosobowej. Dlatego zaimplementowanie funkcji sieciowych przy użyciu modułu bluetooth było wyzwaniem, ale również głównym celem podczas tworzenia gry.
## Profile bluetooth
Istotnym zagadnieniem w standardzie Bluetooth są profile. Są to ogólne wymagania stawiane oprogramowaniu, umożliwiające realizację różnego typu usług telekomunikacyjnych. Zatem profile służą zapewnieniu kompatybilności między aplikacjami oraz urządzeniami Bluetooth pochodzącymi od różnych producentów.
### 1. Ogólny profil dostępu GAP (Generic Access Profile)
Podstawowy profil dostępu wprowadza definicje, zalecenia i wspólne wymagania dotyczące podstawowych trybów pracy i procedur dostępu. Określa on zachowanie urządzenia w stanie oczekiwania i połączenia, które umożliwia zestawienie połączenia pomiędzy urządzeniami Bluetooth, analizę stanu otoczenia i zapewnia odpowiednią poufność.
### 2. Profil aplikacji wykrywania usług SDAP (Service Discovery Application Profile)
Profil ten umożliwia identyfikację usług realizowanych w innych urządzeniach oraz ściągnięcie dostępnych informacji dotyczących tych usług.
### 3. Profil dla telefonii bezprzewodowej CTP (Cordless Telephony Profile)
Profil CTP, który definiuje właściwości i procedury wymagane do współpracy pomiędzy różnymi elementami telefonu „trzy w jednym”. Telefon „trzy w jednym" to rozwiązanie wprowadzające dodatkowy tryb pracy telefonu komórkowego jako radiotelefonu bliskiego zasięgu do połączenia z siecią stacjonarną poprzez stację bazową.
### 4. Profil dla bezprzewodowej komunikacji wewnętrznej IntP (Interkom Profile)
Profil interkomu definiuje wymagania dla urządzeń Bluetooth dotyczące połączeń bezpośrednich pomiędzy telefonami typu „trzy w jednym", tzw. usługa interkomu.
### 5. Profil wirtualnego portu szeregowego SPP (Serial Port Profile)
Profil portu szeregowego opisuje wymagania związane z realizacją emulowanego radiowego łącza szeregowego np. pomiędzy dwoma komputerami.
### 6. Profil dla bezprzewodowego zestawu słuchawkowego HP (Headset Profile)
Umożliwia jego bezprzewodowe połączenie i pełnienie roli urządzenia wejściowego i wyjściowego dla sygnałów dźwiękowych (audio).
### 7. Profil usług modemowych DUN (Dial-up Networking Profile)
Profil dostępu do sieci stosowany jest przez komputer do uzyskania przez niego dostępu do internetu poprzez telefon komórkowy lub modem.
### 8. Profil usług telefaksowych FP (Fax Profile)
Ten profil ma zapewnić dobrze zdefiniowany interfejs między telefonem komórkowym lub telefonem stacjonarnym a komputerem z zainstalowanym oprogramowaniem faksującym.
### 9. Profil dostępu do sieci lokalnej LAN (LAN Access Profile)
Określa zestaw procedur zapewniający bezprzewodowy dostęp do sieci LAN. Definiuje trzy typy zastosowań: udostępnienie połączenia z siecią lokalną pojedynczej stacji bluetooth, klasyczny punkt dostępowy oraz bezpośrednie połączenie między urządzeniami.
### 10. Ogólny profil wymiany danych w postaci obiektów GOEP (Generic Object Exchange Profile)
W ramach usługi transmisji szeregowej wyodrębniono specjalna grupę profili które precyzują wymagania odnośnie wymiany danych w podstacji obiektów. Przykładem wykorzystania tego profilu mogą być aplikacje służące do synchronizacji danych, przesyłania danych oraz wymiany informacji. Urządzeniami które najczęściej korzystają z tego typu profili są laptopy, notatniki elektroniczne czy telefony komórkowe. Profil GOEP określa reguły komunikacji typu „wyślij i pobierz” bazując na architekturze klient-serwer.
### 11. Profil przesyłania obiektów OPP (Object Push Profile)
Profil ten definiuje trzy podstawowe rodzaje operacji: przesyłanie jednego lub większej ilości obiektów, pobranie tzw. wizytówki biznesowej oraz wymianę wizytówek, rozumianą jako następujące po sobie operacje 1 i 2.
### 12. Profil przesyłania plików FTP (File Transfer Profile)
Profil aplikacji transferu plików FTP umożliwia przesyłanie danych w łączu bezprzewodowym.
### 13. Profil synchronizacji danych SP (Synchronization Profile)
Wirtualny port szeregowy stanowi rozszerzenie ogólnego profilu dostępu GAP o elementy konieczne do zapewnienia transmisji w trybie szeregowym. Należą do nich procedury protokołu RFCOMM, zapewniając transport danych oraz, nie podlegający ścisłej standaryzacji moduł emulatora portu szeregowego. Zadaniem emulatora jest ukrycie przed oprogramowaniem użytkownika, bezprzewodowego charakteru łącza.
### 14. Profil rozszerzonego wykrywania usług ESDP (Extended Service Discovery Profile)
Profil ten definiuje, jak urządzenia mogą wykorzystywać profil SDP do wykrywania innych urządzeń z wbudowaną obsługą usług Plug and Play oraz zbierania informacji o tych usługach.
### 15. Profil dostępu do sieci osobistej PAN (Personal Area Networking Profile)
Profil PAN opisuje, jak dwa lub więcej urządzeń wyposażonych w Bluetooth może formować sieć ad-hoc oraz jak ten sam mechanizm może być użyty do uzyskania dostępu do zdalnej sieci poprzez sieciowy punkt dostępu. Profil definiuje sieciowy punkt dostępu, grupową sieć ad-hoc i użytkownika sieci osobistej.
### 16. Profil rodzajowej dystrybucji audio/wideo GAVDP (Generic Audio/Video Distribution Profile)
Profil GAVDP dostarcza podstaw dla A2DP i VDP, podstawowych systemów projektowanych dla dystrybucji strumieni obrazu i dźwięku przy pomocy bezprzewodowej technologii Bluetooth. Typowe użycie tego profilu ma miejsce, kiedy przenośne urządzenie odtwarzające jest inicjatorem, a zestaw słuchawkowy akceptorem.
### 17. Profil zaawansowanej dystrybucji audio A2DP (Advanced Audio Distribution Profile)
Profil A2DP opisuje, jak dźwięk stereofoniczny może być transmitowany ze źródła do odbiornika. Profil definiuje role zarówno źródła, jak i odbiornika.
### 18. Profil dystrybucji wideo VDP (Video Distribution Profile)
Profil ten definiuje, jak urządzenie transmituje obraz ruchomy poprzez bezprzewodową technologię Bluetooth. Przykłady użycia to streaming zmagazynowanego wcześniej filmu z komputera PC do przenośnego odtwarzacza albo z kamery cyfrowej do telewizora.
### 19. Profil zdalnego sterowania audio/wideo AVRCP (Audio/Video Remote Control Profile)
Profil AVRCP dostarcza standardowego interfejsu do sterowania telewizorami, sprzętem Hi-Fi, itp. Profil ten pozwala użytkownikowi na kontrolę wszystkich urządzeń audio/wideo, do których ma on dostęp, przy pomocy jednego pilota zdalnego sterowania (lub innego urządzenia pełniącego tę funkcję).
### 20. Profil “wydruku bez kabla” HCRP (Hard Copy Cable Replacement Profile)
Profil HCRP definiuje, jak, poprzez bezprzewodowe łącze Bluetooth, wykonywane jest drukowanie oparte na sterownikach. Profil ten definiuje role klienta i serwera. Klientem jest urządzenie zawierające sterownik dla serwera, na którym klient chce drukować. Powszechną konfiguracją sprzętową jest komputer PC (klient) drukujący, z wykorzystaniem sterownika, na drukarce pełniącej rolę serwera. Dostarcza to prostej bezprzewodowej alternatywy dla połączenia kablowego pomiędzy urządzeniem a drukarką. HCRP nie reguluje standardu co do faktycznej komunikacji z drukarką, więc dla każdego modelu drukarki konieczne jest zainstalowanie odpowiednich sterowników.
### 21. Profil podstawowego obrazowania BIP (Basic Imaging Profile)
Profil BIP definiuje, jak urządzenie obrazujące może być zdalnie sterowane, jak może drukować oraz jak może przesyłać obrazy do urządzenia magazynującego. Przykładem użycia może być telefon komórkowy sterujący migawką aparatu fotograficznego.
### 22. Profil podstawowego drukowania BPP (Basic Printing Profile)
Profil BPP pozwala urządzeniom wysyłać tekst, e-maile, wizytówki, obrazy, itp. do drukarki. Profil ten różni się od HCRP tym, że nie wymaga zainstalowanych sterowników dla konkretnej drukarki. Sprawia to, że jest on odpowiedni dla takich urządzeń, jak telefon komórkowy czy aparat cyfrowy, w których nie można łatwo uaktualnić sterowników zależnych od producenta drukarki.
### 23. Profil wspólnego dostępu do sieci ISDN CIP (Common ISDN Access Profile)
Profil CIP definiuje zaopatrzenie w usługi ISDN poprzez Bluetooth w sposób, który pozwala interfejsom aplikacyjnym być implementowanymi bez utraty wstecznej kompatybilności z już istniejącymi aplikacjami ISDN opartymi na CAPI (Common-ISDN-Application Programming Interface).
### 24. Profil “wolne ręce” HFP (Hands-Free Profile)
Profil HFP opisuje, jak urządzenie bramy wejściowej może być użyte do wykonywania i odbierania rozmów poprzez urządzenie niewymagające używania rąk. Typową konfiguracją dla tego profilu jest samochód używający telefonu komórkowego jako bramy wejściowej. Zainstalowane w samochodzie głośniki od radia służą do odbioru, a mikrofon do nadawania sygnału mowy w czasie prowadzonej rozmowy. W środowisku domowym lub biurowym HFP może być również stosowany poprzez komputer PC pełniący rolę słuchawki telefonicznej telefonu komórkowego.
### 25. Profil urządzeń interfejsu człowiek-maszyna HID (Human Interface Device Profile)
Profil HID definiuje protokoły, procedury oraz opcje używane przez urządzenia HID z Bluetoothem, takie jak klawiatury, urządzenia wskazujące, manipulatory do gier oraz urządzenia zdalnego monitoringu.
### 26. Profil dostępu do karty SIM SAP (SIM Access Profile)
Profil SAP pozwala urządzeniom, takim jak telefony samochodowe z wbudowanym nadajnikiem-odbiornikiem GSM, łączyć się z kartą SIM w telefonie wyposażonym w łącze Bluetooth. W takiej sytuacji telefon samochodowy nie potrzebuje już osobnej karty SIM.
# Bluetooth w grze
Po rozpoczęciu gry i uzyskaniu połączenia pomiędzy dwoma graczami jeden z użytkowników staje się hostem, natomiast drugi klientem. Drugi użytkownik wysyła zapytanie do serwera. Po wylosowaniu początkowego activity, informacje wysyłane są od hosta do klienta. Istnieje możliwość wystąpienia opóźnień lecz są one nieznaczne. Po każdej rozegranej turze na zakończenie potyczki wyświetlany jest ekran podsumowania, który zawiera informacje o zdobytych punktach oraz kto zdobył ich największą ilość.
## bluetooth_setup activity
Layout bluetooth_setup określa interfejs aplikacji odpowiedzialny za ustawienia dotyczące łączenia/zarządzania grą multiplayer przy użyciu modułu bluetooth.
```java
<TextView
        android:id="@+id/oppName"
        android:layout_width="144dp"
        android:layout_height="60dp"
        android:layout_marginBottom="8dp"
        android:layout_marginLeft="8dp"
        android:layout_marginRight="8dp"
        android:layout_marginTop="8dp"
        android:text="TextView"
        app:layout_constraintBottom_toTopOf="@+id/connectedGo"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/przeciwnik"
        app:layout_constraintVertical_bias="0.1"
        android:layout_marginStart="8dp"
        android:layout_marginEnd="8dp"
        android:textColor="@color/white"
        android:textSize="25sp" />
```

## bluetooth_discovery activity
Z kolei bluetooth_discovery jest odpowiedzialny za interfejs wyszukiwania oponentów. Na ekranie urządzenia wyświetla się lista dostępnych urządzeń, z którymi gracz ma możliwość się połączyć. 
```java
<ListView
        android:id="@+id/foundDevicesListView"
        android:layout_width="224dp"
        android:layout_height="304dp"
        android:layout_marginBottom="60dp"
        android:layout_marginLeft="8dp"
        android:layout_marginRight="8dp"
        android:layout_marginTop="8dp"
        android:choiceMode="singleChoice"
        android:clickable="false"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintVertical_bias="0.63" />
```