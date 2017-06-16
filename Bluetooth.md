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