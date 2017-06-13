# Randomizowanie mini gry
Ta klasa odpowiedzialna jest za losowanie assetów w każdej z mini gier.
## generateQuestion
Metoda generateQuestion odpowiedzialna jest losowanie assetów dla poszczególnych gier z random_characters. Wykorzystuje do tego specjalnie stworzoną listę, w której znajdują się poszczególne assety z odpowiednim nazewnictwem.

```java
public String generateQuestion(){
        setImgs(context.getResources().obtainTypedArray(R.array.alfabet));
        Random rand = new Random();
        //losujemy obrazek
        int rndInt = rand.nextInt(getImgs().length()-1);
        setResID(getImgs().getResourceId(rndInt, 0));
        String name = context.getResources().getResourceName(getResID());
        setAnswer(modifyAnsw(name));
        return getAnswer();
    }
```

## modifyAnsw
Z kolei metoda modifyAnsw wykorzystuje wyrażenia regularne, czyli regexy. Wyrażenia te obsługiwane są przez dwie klasy z biblioteki standardowej, Pattern oraz Matcher. Funkcja sprawdza czy nazwy assetów zamieszczone w specjalnej liście pasują do wzorca. 

```java
    public String modifyAnsw(String line){
        String pattern = "\\_(\\w*)";
        Pattern r = Pattern.compile(pattern);
        Matcher m = r.matcher(line);
        String answ = null;
        if (m.find( )) {
            System.out.println("Found value: " + m.group(1) );
            answ = (m.group(1)).replace("_", " ");
            //answ = m.group(1);
        }else {
            System.out.println("NO MATCH");
        }
        return answ;
    }
```
