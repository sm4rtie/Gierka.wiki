# Co zawiera Activity
## Deklaracje
Na samym początku klasy znajdują się zadeklarowane elementy interfejsu wymagane do działania aplikacji takie jak przycisk główny, textview z opcją wyśrodkowania, odpowiedzialny za wyświetlanie wyniku, licznika czasu oraz informacji o poprawnie bądź źle wykonanej łamigłówce.
```java
gameBtn4 = (Button) findViewById(R.id.gameBtn4);
countdownTxt = (TextView) findViewById(R.id.countdownTxt);
countdownTxt.setGravity(Gravity.CENTER);
anscheckTxt = (TextView) findViewById(R.id.anscheckTxt);
anscheckTxt.setGravity(Gravity.CENTER);
gameImage = (ImageView) findViewById(R.id.gameImg4);
scoreLabel = (TextView) findViewById(R.id.scoreLabel);
scoreLabel.setText("Score : " + point);
mAdView = (AdView) findViewById(R.id.adView);
AdRequest adRequest = new AdRequest.Builder().build();
mAdView.loadAd(adRequest);
setScreen();
```
## checkAnsw
W funkcji checkAnsw znajduje się warunek if, którego zadaniem jest obsługa punktacji w grze. Po poprawnie rozwiązanej łamigłówce aplikacja dodaje 1 punkt to puli zsumowanych punktów. Natomiast w momencie udzielenia złej odpowiedzi gra odejmuje punkty. W kolejnym warunku if aplikacja nalicza zmienną tura. W momencie 7 krotnej nieudzielonej poprawnie odpowiedzi gra losuje kolejne activity.
```java
public int checkAnsw(){
        if(answer.equalsIgnoreCase("tak")){
            res.setPoint(point+1);
            point += 1;
            scoreLabel.setText("Score : " + point);
            anscheckTxt.setText("Punkt!");
            gp = new GamePicker().getRandGame();
            openActivity(gp);
        } else {
            anscheckTxt.setText("Źle!");
            res.setPoint(point-1);
            point -= 1;
            scoreLabel.setText("Score : " + point);
            if(tura>6){
                gp = new GamePicker().getRandGame();
                openActivity(gp);
            }
            else {
                setScreen();
                tura++;
            }

        }
        BluetoothDev.writeResult(point);
        return point;
    }
```

## startTimer
Na samym końcu klasy znajduje się funkcja startTimer odpowiedzialna za obsługę licznika czasowego. Gracz co turę otrzymuje 5 sekund na udzielenie poprawnej odpowiedzi.
```java
void startTimer() {
        cTimer = new CountDownTimer(6000, 1000) {
            public void onTick(long millisUntilFinished) {
                countdownTxt.setText(" " + millisUntilFinished / 1000);
                time = 6000 - millisUntilFinished;
            }
```
