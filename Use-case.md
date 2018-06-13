
* # Podstawowe (Użytkownik jako administrator)
UC1_P: Użytkownik chce zmienić temperaturę. Główny scenariusz sukcesu:
1. Użytkownik wchodzi na główny panel „menu”, gdzie jest lista wszystkich pokojów 
2. Użytkownik wybiera numer pokoju 
3. Włącza się panel z opisem pokoju, gdzie są informacje o podtrzymywanej temperaturze, CO2, stan drzwi oraz stan światła
4. Użytkownik klika na "+"/ "-" 
5. Temperatura zwiększa się /zmniejsza się
6. Użytkownik wraca na główny panel klikając przycisk „menu” 

Alternatywny scenariusz 1:
* 4a. Użytkownik probuje zwiększyć temperature powyżej ustalonego progu
* 5a. Na ekranie pojawią się okienko z napisem błąd
* 6a. Automatyczny powrót do okienka z pokojem

Alternatywny scenariusz 2:
* 4b. Użytkownik probuje zmniejszyć temperature powyżej ustalonego progu
* 5b. Na ekranie pojawią się okienko z napisem błąd
* 6b. Automatyczny powrót do okienka z pokojem

UC2_P: Użytkownik chcę zmienić stan światła. Główny scenariusz sukcesu:
1. Użytkownik wchodzi na główny panel „menu”, gdzie jest lista wszystkich pokojów 
2. Użytkownik wybiera numer pokoju 
3. Włącza się panel z opisem pokoju, gdzie są informacje o podtrzymywanej temperaturze, stan drzwi CO2 oraz stan światła 
4. Użytkownik klika na przycisk „false” koło światła Światło zmienia na „true” 
5. Użytkownik wraca na główny panel klikając przycisk „menu”

UC3_P: Użytkownik chcę zobaczyć stan CO2. Główny scenariusz sukcesu:
1. Użytkownik wchodzi na główny panel „menu”, gdzie jest lista wszystkich pokojów 
2. Użytkownik wybiera numer pokoju 
3. Włącza się panel z opisem pokoju, gdzie są informacje o podtrzymywanej temperaturze, stan drzwi CO2 oraz stan światła 

## Podstawowe (Użytkownik jako pracownik)
UC3_P: Użytkownik chcę zobaczyć stan pokoju. Główny scenariusz sukcesu:
1. Użytkownik wchodzi na główny panel „menu”, gdzie jest lista wszystkich pokojów 
2. Użytkownik wybiera numer pokoju 
3. Włącza się panel z opisem pokoju, gdzie są informacje o podtrzymywanej temperaturze, stan drzwi CO2 oraz stan światła

* # Drzwi (Użytkownik jako administrator)
UC1_D: Użytkownik chcę zobaczyć stan drzwi. Główny scenariusz sukcesu:
1. Użytkownik wchodzi na główny panel „menu”, gdzie jest lista wszystkich pokojów 
2. Użytkownik wybiera numer pokoju 
3. Włącza się panel z opisem pokoju, gdzie są informacje o podtrzymywanej temperaturze, stan drzwi CO2 oraz stan światła

## Drzwi (Użytkownik jako pracownik)
UC2_D: Użytkownik chcę wejść do pokoju. Główny scenariusz sukcesu:
1. Użytkownik wkłada swoją kartę ID do czytnika
2. Czytnik skanuje kartę i sprawdza numer w bazie
3. Numer jest zgodny
4. Otwierają się drzwi i stan drzwi w tym pokoju zmienia się na "true"

* # Zarządzanie pracownikami (Użytkownik jako administrator)
1. Użytkownik wchodzi na główny panel „menu”
2. Klika na przycisk "zarządzanie"
3. Wpisuje numer ID i klika dodać/usunąć 
4. Podane ID znika z bazy/dodaje się do bazy

Alternatywny scenariusz 1:
* 3a. Numer ID nieprawidłowy
* 4a. Na akranie pojawią się napis "ID nie istnieje"
* 5a. Powrót do menu

* # Alarm
UC1_A: Włączanie alarmu przeciwpożarowego:
1. Czujniki podają sygnał do systemu
2. System włącza alarmowy sygnał w budynku
3. Na ekranach pojawiają się napisy alarm pożarowy
4. Wszystkie drzwi są automatycznie otwierane
5. Automatyczne informowanie służby przeciwpożarowej

UC2_A: Włączanie alarmu przeciwwłamaniowego:
1. Czujniki podają sygnał do systemu
2. System włącza alarmowy sygnał w budynku
3. Drzwi w danym pokoju automatycznie zamykają się
4. Automatyczne informowanie policji

UC3_A: Włączanie alarmu w przypadku nieprawidłowej ilości CO2:
1. Czujniki podają sygnał do systemu
2. System włącza alarmowy sygnał w budynku
3. Na ekranach w danym pokoju pojawiają się napisy alarm CO2

* # System Audio (Użytkownik jako administrator)
UC1_AS: Użytkownik chce nadać komunikat głosowy dla wybranych pomieszczeń
1. Użytkownik wchodzi na główny panel "menu", gdzie jest lista wszystkich pokoi, ikona glosnika i ikona kamery.
2. Klika w ikonę głośnika.
3. Wyświetla się plan budynku oraz napisy "OK" i "POWRÓT".
4. Użytkownik zaznacza pomieszczenia, do których chce nadać komunikat.
5. Naciska przycisk "OK".
6. Wyświetlają się napisy "START" i "KONIEC".
7. Użytkownik naciska "START" i nadaje komunikat głosowy.


* # Monitoring (Użytkownik jako administrator)
UC1_M: Użytkownik chce zobaczyć aktualny obraz z kamer
1. Użytkownik wchodzi na główny panel "menu", gdzie jest lista wszystkich pokoi, ikona glosnika i ikona kamery.
2. Klika w ikonę kamery.
3. Wyświetla się plan budynku oraz napisy "OK", "POWRÓT".
4. Użytkownik zaznacza pomieszczenia, z których chce mieć obraz.
5. Naciska "OK".
6. Wyświetla się obraz z wybranych kamer oraz napis "HISTORIA".


UC2_M: Użytkownik chce zobaczyć historię monitoringu 
1. Użytkownik wchodzi na główny panel "menu", gdzie jest lista wszystkich pokoi, ikona glosnika i ikona kamery.
2. Klika w ikonę kamery.
3. Wyświetla się plan budynku oraz napisy "OK", "POWRÓT".
4. Użytkownik zaznacza pomieszczenia, z których chce zobaczyć historię.
5. Naciska "OK".
6. Wyświetla się aktualny obraz z wybranych kamer oraz napis "HISTORIA".
7. Użytkownik klika napis "HISTORIA".
8. Wyświetla się formularz z datą oraz napisy "OK" i "POWRÓT".
9. Użytkownik wypełnia formularz i klika "OK".
10. Wyświetla się obraz z kamer z wybranego okresu oraz przyciski zatrzymywania i przewijania wideo.

* # System przeciwpożarowy (Użytkownik jako administrator)
UC1_PZ: Alar pożarowy
1. Czujniki informują system o przewyższeniu temperatury i dymu 
2. System zgłasza to do administratora
3. Administrator zatwierdza alarm
4. Głośniki informują cały budynek
5. Automatycznie otwierają się wszystkie drzwi
6. System informuje służby przeciwpożarowe
