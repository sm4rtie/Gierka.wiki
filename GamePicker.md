# Randomizowanie gry

Klasa GamePicker posiada listę unikalnych, stworzonych na potrzeby aplikacji, mini gier. Po uruchomieniu tury losowane są activities. Po wylosowaniu z listy activity jest usuwane po to aby aplikacja nie wylosowała go ponownie. Był to konieczny zabieg z tego względu iż w przeciwnym wypadku byłaby możliwość, że gracz otrzymałby dwa, trzy a nawet więcej razy pod rząd tą samą mini grę. Rezultatem byłaby szybka rezygnacja z rozgrywki. Po wylosowaniu wszystkich activities gra się kończy i lista jest na nowo zapełniana.

fragment kodu pliz