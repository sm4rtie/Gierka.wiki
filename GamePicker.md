# Randomizowanie gry

Klasa GamePicker posiada listę unikalnych, stworzonych na potrzeby aplikacji, mini gier. Po uruchomieniu tury losowane są activities. Po wylosowaniu z listy activity jest usuwane po to aby aplikacja nie wylosowała go ponownie. Był to konieczny zabieg z tego względu iż w przeciwnym wypadku byłaby możliwość, że gracz otrzymałby dwa, trzy a nawet więcej razy pod rząd tą samą mini grę. Rezultatem byłaby szybka rezygnacja z rozgrywki. Po wylosowaniu wszystkich activities gra się kończy i lista jest na nowo zapełniana.

'''java
public class GamePicker {
    private static ArrayList<Class> activities = new ArrayList<Class>(Arrays.asList( MyszActivity.class, MinkaActivity.class, KolkaActivity.class, AlfabetActivity.class, KoloryActivity.class, Kolory2Activity.class, LodyActivity.class, PorownanieActivity.class, RownaniaActivity.class, OrtoActivity.class, KrowaActivity.class, PandaActivity.class, ZapalkiActivity.class, LodzikiActivity.class, SnajperActivity.class, KwadratyActivity.class));
    private static Class randGame;
    public GamePicker(){

        if(getActivities().size() == 1){
            setRandGame(result.class);
            activities = new ArrayList<Class>(Arrays.asList( MyszActivity.class, MinkaActivity.class, KolkaActivity.class, AlfabetActivity.class, KoloryActivity.class, Kolory2Activity.class, LodyActivity.class, PorownanieActivity.class, RownaniaActivity.class, OrtoActivity.class, KrowaActivity.class, PandaActivity.class, ZapalkiActivity.class, LodzikiActivity.class, SnajperActivity.class, KwadratyActivity.class));
        }
else {
            Class that = getActivities().get(new Random().nextInt(getActivities().size()));
            getActivities().remove(that); // after using, remove from list
            setRandGame(that);
        }

    }
'''
