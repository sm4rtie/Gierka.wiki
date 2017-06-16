# Bluetooth
Bluetooth jest jedną z najważniejszych opcji w grze. Tak na prawdę z perspektywy gameplayu najistotniejszą. Pozwala na rozgrywkę multiplayer z innymi graczami. RandomLogic istotnie oparta jest głównie na rozgrywce wieloosobowej. Dlatego zaimplementowanie funkcji sieciowych przy użyciu modułu bluetooth było wyzwaniem, ale również głównym celem podczas tworzenia gry.
## Profile bluetooth
Istotnym zagadnieniem w standardzie Bluetooth są profile. Są to ogólne wymagania stawiane oprogramowaniu, umożliwiające realizację różnego typu usług telekomunikacyjnych. Zatem profile służą zapewnieniu kompatybilności między aplikacjami oraz urządzeniami Bluetooth pochodzącymi od różnych producentów.
### 1. Ogólny profil dostępu GAP (Generic Access Profile)
Podstawowy profil dostępu wprowadza definicje, zalecenia i wspólne wymagania dotyczące podstawowych trybów pracy i procedur dostępu. Określa on zachowanie urządzenia w stanie oczekiwania i połączenia, które umożliwia zestawienie połączenia pomiędzy urządzeniami Bluetooth, analizę stanu otoczenia i zapewnia odpowiednią poufność.
### Profil aplikacji wykrywania usług SDAP (Service Discovery Application Profile)
Profil ten umożliwia identyfikację usług realizowanych w innych urządzeniach oraz ściągnięcie dostępnych informacji dotyczących tych usług.
### Profil dla telefonii bezprzewodowej CTP (Cordless Telephony Profile)
Profil CTP, który definiuje właściwości i procedury wymagane do współpracy pomiędzy różnymi elementami telefonu „trzy w jednym”. Telefon „trzy w jednym" to rozwiązanie wprowadzające dodatkowy tryb pracy telefonu komórkowego jako radiotelefonu bliskiego zasięgu do połączenia z siecią stacjonarną poprzez stację bazową.
### Profil dla bezprzewodowej komunikacji wewnętrznej IntP (Interkom Profile)
Profil interkomu definiuje wymagania dla urządzeń Bluetooth dotyczące połączeń bezpośrednich pomiędzy telefonami typu „trzy w jednym", tzw. usługa interkomu.
### Profil wirtualnego portu szeregowego SPP (Serial Port Profile)
Profil portu szeregowego opisuje wymagania związane z realizacją emulowanego radiowego łącza szeregowego np. pomiędzy dwoma komputerami.