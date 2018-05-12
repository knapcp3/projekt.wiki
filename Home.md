
# **1.Use case**
* # Podstawowe
UC1: Użytkownik chcę zmienić temperaturę. Główny scenariusz sukcesu:
Użytkownik wchodzi na główny panel „menu”, gdzie jest lista wszystkich pokojów 
Użytkownik wybiera numer pokoju 
Włącza się panel z opisem pokoju, gdzie są informacje o podtrzymywanej temperaturze, CO2, stan drzwi oraz stan światła
Użytkownik wpisuje pożądaną temperaturę w wyznaczone miejsce i klika na przycisk „zmiana” 
Temperatura zwiększa się 
Użytkownik wraca na główny panel klikając przycisk „menu” 

UC2: Użytkownik chcę zmienić stan światła. Główny scenariusz sukcesu:
Użytkownik wchodzi na główny panel „menu”, gdzie jest lista wszystkich pokojów 
Użytkownik wybiera numer pokoju 
Włącza się panel z opisem pokoju, gdzie są informacje o podtrzymywanej temperaturze, stan drzwi CO2 oraz stan światła 
Użytkownik klika na przycisk „false” koło światła Światło zmienia na „true” 
Użytkownik wraca na główny panel klikając przycisk „menu”

UC3: Użytkownik chcę zobaczyć stan CO2. Główny scenariusz sukcesu:
Użytkownik wchodzi na główny panel „menu”, gdzie jest lista wszystkich pokojów 
Użytkownik wybiera numer pokoju 
Włącza się panel z opisem pokoju, gdzie są informacje o podtrzymywanej temperaturze, stan drzwi CO2 oraz stan światła 

* # Drzwi 
UC4: Użytkownik chcę zobaczyć stan drzwi. Główny scenariusz sukcesu:
Użytkownik wchodzi na główny panel „menu”, gdzie jest lista wszystkich pokojów 
Użytkownik wybiera numer pokoju 
Włącza się panel z opisem pokoju, gdzie są informacje o podtrzymywanej temperaturze, stan drzwi CO2 oraz stan światła

UC5: Użytkownik chcę wejść do pokoju. Główny scenariusz sukcesu:
Użytkownik wkłada swoją kartę ID do czytnika
Czytnik skanuje kartę i sprawdza numer w bazie
Numer jest zgodny
Otwierają się drzwi i stan drzwi w tym pokoju zmienia się na "true"

* # Alarm