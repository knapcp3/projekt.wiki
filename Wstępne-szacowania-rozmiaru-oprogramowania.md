# Wejście:
* Proste: 2*3
* Średnie: 2*4
* Złożone: 0*6
* Razem: 6+8=14

# Wyjście:
* Proste: 1*4
* Średnie: 2*5
* Złożone: 2*7
* Razem: 4+10+14=28

# Zapytanie:
* Proste: 4*3
* Średnie: 0*4
* Złożone: 0*6
* Razem: 12

# Pliki wewnętrzne:
* Proste: 0*4
* Średnie: 2*10
* Złożone: 1*15
* Razem: 35

# Pliki zewnętrzne interfejsy:
* Proste: 3*5
* Średnie: 2*7
* Złożone: 1*10
* Razem: 15+14+10=39

* Wstępne oszacowanie=UT=39+35+12+28+14=89+39=128

Współczynniki wpływu:
1. 4
2. 0
3. 4
4. 3
5. 3
6. 2
7. 3
8. 3
9. 0
10. 3
11. 1
12. 4
13. 2
14. 5

* CM = 0.65 + 0.01 *(4+0+4+3+3+2+3+3+0+3+1+4+2+5)=1.02
*  **FP** = UT * CM=128*1.02=130.56
*  **LOC** =FP*53=6919.68

* Liczba stron dokumentacji = 130.56^1.15=270
* Liczby przypadków testowych = 130.56^1.12=345
* Czasochłonność pracy = 7
* Liczba osób = 1