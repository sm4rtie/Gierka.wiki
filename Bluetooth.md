# Bluetooth
Bluetooth jest jedną z najważniejszych opcji w grze. Tak na prawdę z perspektywy gameplayu najistotniejszą. Pozwala na rozgrywkę multiplayer z innymi graczami. RandomLogic istotnie oparta jest głównie na rozgrywce wieloosobowej. Dlatego zaimplementowanie funkcji sieciowych przy użyciu modułu bluetooth było wyzwaniem, ale również głównym celem podczas tworzenia gry.

## Opis działania
Po rozpoczęciu gry i uzyskaniu połączenia pomiędzy dwoma graczami jeden z użytkowników staje się hostem, natomiast drugi klientem. Drugi użytkownik wysyła zapytanie do serwera. Po wylosowaniu początkowego activity, informacje wysyłane są od hosta do klienta. Istnieje możliwość wystąpienia opóźnień lecz są one nieznaczne. Po każdej rozegranej turze na zakończenie potyczki wyświetlany jest ekran podsumowania, który zawiera informacje o zdobytych punktach oraz kto zdobył ich największą ilość.

## bluetooth_setup activity


## bluetooth_discovery activity
