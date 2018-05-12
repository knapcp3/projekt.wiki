
# **1.Use case**
* # Podstawowe (Użytkownik jako administrator)
UC1: Użytkownik chcę zmienić temperaturę. Główny scenariusz sukcesu:
1. Użytkownik wchodzi na główny panel „menu”, gdzie jest lista wszystkich pokojów 
2. Użytkownik wybiera numer pokoju 
3. Włącza się panel z opisem pokoju, gdzie są informacje o podtrzymywanej temperaturze, CO2, stan drzwi oraz stan światła
4. Użytkownik wpisuje pożądaną temperaturę w wyznaczone miejsce i klika na przycisk „zmiana” 
5. Temperatura zwiększa się 
6. Użytkownik wraca na główny panel klikając przycisk „menu” 

UC2: Użytkownik chcę zmienić stan światła. Główny scenariusz sukcesu:
1. Użytkownik wchodzi na główny panel „menu”, gdzie jest lista wszystkich pokojów 
2. Użytkownik wybiera numer pokoju 
3. Włącza się panel z opisem pokoju, gdzie są informacje o podtrzymywanej temperaturze, stan drzwi CO2 oraz stan światła 
4. Użytkownik klika na przycisk „false” koło światła Światło zmienia na „true” 
5. Użytkownik wraca na główny panel klikając przycisk „menu”

UC3: Użytkownik chcę zobaczyć stan CO2. Główny scenariusz sukcesu:
1. Użytkownik wchodzi na główny panel „menu”, gdzie jest lista wszystkich pokojów 
2. Użytkownik wybiera numer pokoju 
3. Włącza się panel z opisem pokoju, gdzie są informacje o podtrzymywanej temperaturze, stan drzwi CO2 oraz stan światła 

## Podstawowe (Użytkownik jako pracownik)

* # Drzwi (Użytkownik jako administrator)
UC4: Użytkownik chcę zobaczyć stan drzwi. Główny scenariusz sukcesu:
1. Użytkownik wchodzi na główny panel „menu”, gdzie jest lista wszystkich pokojów 
2. Użytkownik wybiera numer pokoju 
3. Włącza się panel z opisem pokoju, gdzie są informacje o podtrzymywanej temperaturze, stan drzwi CO2 oraz stan światła

## Drzwi (Użytkownik jako pracownik)
UC5: Użytkownik chcę wejść do pokoju. Główny scenariusz sukcesu:
1. Użytkownik wkłada swoją kartę ID do czytnika
2. Czytnik skanuje kartę i sprawdza numer w bazie
3. Numer jest zgodny
4. Otwierają się drzwi i stan drzwi w tym pokoju zmienia się na "true"

* # Alarm