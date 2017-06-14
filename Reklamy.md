# Implementacja reklam
Na samym początku wymagane było zainstalowanie poszczególnych opcji w Android Settings widocznych na poniższym screenie.

![](https://github.com/sm4rtie/Gierka/raw/mart/app/src/main/res/drawable/screen_wiki1.PNG "Dodawanie google play services")

Następnie należało dodać wymagane biblioteki do obsługi reklam w aplikacji.

![](https://github.com/sm4rtie/Gierka/raw/mart/app/src/main/res/drawable/screen_wiki2.PNG "Dodawanie bibliotek odpowiedzialnych za reklamy")

Poniżej znajduje się zawartość pliku AndroidManifest. Kod odpowiedzialny jest za uzyskanie permission - przyzwolenia na dostęp do usług sieciowych.
```
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
```

```
<meta-data android:name="com.google.android.gms.version"
    android:value="@integer/google_play_services_version"/>
```

```
<activity android:name="com.google.android.gms.ads.AdActivity"
    android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"
    android:theme="@android:style/Theme.Translucent"/>
```
# Banner
Wyświetlanie małego paska z reklamą.
## Activity
Activity odpowiedzialne jest za wygląd ogólny interfejsu. Zadeklarowana jest tutaj wysokość i szerokość okna, id, górny margines itp.
```
    <com.google.android.gms.ads.AdView
        android:id="@+id/adView"
        android:layout_width="wrap_content"
        android:layout_height="50dp"
        android:layout_marginTop="-134dp"
        app:adSize="BANNER"
        app:adUnitId="ca-app-pub-3940256099942544/6300978111"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/gameImg"
        android:layout_marginBottom="8dp"
        app:layout_constraintBottom_toTopOf="@+id/gameBtn4"></com.google.android.gms.ads.AdView>
```
![](https://github.com/sm4rtie/Gierka/blob/mart/18983176_1432958163429992_517843760_n.png)
## Deklaracja activity w klasie
Deklaracja activity w każdej z klas służy do zainicjowania banneru.
```java
mAdView = (AdView) findViewById(R.id.adView);
AdRequest adRequest = new AdRequest.Builder().build();
mAdView.loadAd(adRequest);
```

# Interstitial
W klasie Result znajduje się kod odpowiedzialny za wyświetlanie dużej reklamy. setAdUnitId w nawiasie posiada zapisane id przykładowej reklamy pobieranej z internetu.
```java
        interstitial = new InterstitialAd((this));
        interstitial.setAdUnitId("ca-app-pub-0664570763252260/3326342124");
        AdRequest adRequest = new AdRequest.Builder().build();
        interstitial.loadAd(adRequest);
        interstitial.setAdListener(new AdListener() {
            @Override
            public void onAdLoaded() {
                displayInterstital();
            }
        });
```
![](https://github.com/sm4rtie/Gierka/blob/mart/ad.png)