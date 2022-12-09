# aaa

# Čo kto robil tento týždeň
- úprava modelov (štruktúry dát a databázy) - Matúš Kočalka a Matúš Bystrický

# Completna prerabka struktury (perzistentneho modelu)
## Zamestnanec
- zamestnanec má tri polia pozicia, oddelenie a pracovisko, ktore jednoznacne definuju jedno pravidlo s nazvom StatnePravidlo
- kazdy zamestannec ma presne jedno StatnePravidlo
- zamestnanec ma pole zmemmost, ktore definuje pravidlo na zaklade zmennosti, s nazvom PravidloZmennost
- kazdy zamestnanec ma prave jedno PravidloZmennost
- zamestnanec moze, nemusi mat este jedno vlastne, individualne pravidlo, v ktorom uzivatel vie definovat extra vyniky na prehlidky individualne pre zamestnanca.
## Rule
- zrusenie vsetkych policok okrem id. Rule je iba prepojovacia tabulka, pre nasledujuce tri specifikacie pravidla
### Pozicia
### Zmennost
### Individualne

 
