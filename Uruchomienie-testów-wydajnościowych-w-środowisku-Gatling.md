Kolejność wykonywania zadań:

1. Uruchomienie kontenera w Dokerze
   * sprawdzenie czy kontener jest uruchomiony
     `docker ps -a`
   * uruchomienie kontenera
     `docker start some-mysql`
2. Uruchomienie aplikacji
3. Uruchomienie frameworku testowego
   Wchodzimy  katalogu test -> scala, znajdują się tam katalog zawierający klasy implementujące testy. 
5. Aby uruchomić testy:
   * uruchamimy klasę `Engine`
   * wybieramy jeden z testów wpisując numer do konsolica
   * zostawiamy puste pole lub wpisujemy opis

Wszystkie wyniki są dostępne w katalogu src -> target -> gatling

 

