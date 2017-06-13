# Bluetooth
Bluetooth jest jedną z najważniejszych opcji w grze. Tak na prawdę z perspektywy gameplayu najistotniejszą. Pozwala na rozgrywkę multiplayer z innymi graczami. RandomLogic istotnie oparta jest głównie na rozgrywce wieloosobowej. Dlatego zaimplementowanie funkcji sieciowych przy użyciu modułu bluetooth było wyzwaniem, ale również głównym celem podczas tworzenia gry.

## Opis działania
Po rozpoczęciu gry i uzyskaniu połączenia pomiędzy dwoma graczami jeden z użytkowników staje się hostem, natomiast drugi klientem. Drugi użytkownik wysyła zapytanie do serwera. Po wylosowaniu początkowego activity, informacje wysyłane są od hosta do klienta. Istnieje możliwość wystąpienia opóźnień lecz są one nieznaczne. Po każdej rozegranej turze na zakończenie potyczki wyświetlany jest ekran podsumowania, który zawiera informacje o zdobytych punktach oraz kto zdobył ich największą ilość.

## bluetooth_setup activity
Layout bluetooth_setup określa interfejs aplikacji odpowiedzialny za ustawienia dotyczące łączenia/zarządzania grą multiplayer przy użyciu modułu bluetooth.
```java
<TextView
        android:id="@+id/przeciwnik"
        android:layout_width="197dp"
        android:layout_height="52dp"
        android:layout_marginEnd="8dp"
        android:layout_marginLeft="8dp"
        android:layout_marginRight="8dp"
        android:layout_marginStart="8dp"
        android:layout_marginTop="257dp"
        android:text="Przeciwnik: "
        app:layout_constraintHorizontal_bias="0.666"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        android:textColor="@color/white"
        android:textSize="25sp" />
```

## bluetooth_discovery activity
