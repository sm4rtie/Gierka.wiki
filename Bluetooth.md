# Bluetooth
Bluetooth jest jedną z najważniejszych opcji w grze. Tak na prawdę z perspektywy gameplayu najistotniejszą. Pozwala na rozgrywkę multiplayer z innymi graczami. RandomLogic istotnie oparta jest głównie na rozgrywce wieloosobowej. Dlatego zaimplementowanie funkcji sieciowych przy użyciu modułu bluetooth było wyzwaniem, ale również głównym celem podczas tworzenia gry.

## Opis działania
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