# Czynniki środowiskowe:
* E1: 4
* E2: 4
* E3: 4
* E4: 3
* E5: 1
* E6: 4
* E7: 2
* E8: 2
ECF=1.4+(-0.03*(1.5*4+0.5*4+1*4+0.5*3+1*1+2*4-1*2-1*2))=0.845

# Czynniki techniczne:
* T1: 0
* T2: 3
* T3: 2
* T4: 1
* T5: 4
* T6: 5
* T7: 2
* T8: 1
* T9: 3
* T10: 4
* T11: 3
* T12: 4
* T13: 1
TCF= 0.6+(0.01+(0*2+3*1+2*1+1*1+4*1+5*0.5+0.5*2+2*1+3*1+4*1+3*1+4*1+1*1))=0.905

# Aktorzy:
* Aktor prosty: 2
* Aktor średni: 0
* Aktor złożony: 1
UAW=2*1+0*2+1*3=5

# Przypadki użycia:
* Prosty: 10
* Średni: 2
* Złożony: 0
UUCW=10*5+2*10+0*15=70

### Wyniki
* UUCP=UAW+UUCW=5+70=75
* UCP=UUCP*TCF*ECF=75*0.905*0.845=57.35
* PF=20
* Pracochłonność=UCP*PF=57.35*20=1147