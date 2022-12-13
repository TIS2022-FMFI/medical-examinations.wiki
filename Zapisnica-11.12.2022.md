# Co kto robil tento tyzden
- úprava modelov (štruktúry dát a databázy) - Matúš Kočalka a Matúš Bystrický
- pridane views, urls a templates po zmene struktury (City, Department, Rule, PositionRule, ShiftRule), oprava excel parsera a pridane nacitavanie oddelenia, pozicie, zmennosti a mesta - Matúš Bystrický
- upravy navrhu GUI podla zadavatelky, uprava html podla potreby, prve verzie CSS, pridanie funkcionality loginrequired tam kde chybala, navrhy tabuliek v CSS, register formular CSS - Martin Frank

# Kompletna prerabka struktury (perzistentneho modelu)
## EmployeesRule
- vymazanie tabulky z modelu

## Employee
- zamestnanec má tri polia pozicia, oddelenie a pracovisko, ktore jednoznacne definuju jedno pravidlo s nazvom StatnePravidlo
- kazdy zamestannec ma presne jedno StatnePravidlo
- zamestnanec ma pole zmemmost, ktore definuje pravidlo na zaklade zmennosti, s nazvom PravidloZmennost
- kazdy zamestnanec ma prave jedno PravidloZmennost
- zamestnanec moze, nemusi mat este jedno vlastne, individualne pravidlo, v ktorom uzivatel vie definovat extra vyniky na prehlidky individualne pre zamestnanca.

## Rule
- zrusenie vsetkych policok okrem id. Rule je iba prepojovacia tabulka, pre nasledujuce tri specifikacie pravidla a rulesExamination
### PositionRule
- obsahuje odkaz na rule table
- ma svoj nazov
- odkaz na tabulku deartment 
### ShiftRule (Zmennost)
- ma svoj nazov
- obsahuje odkaz na rule table
### HidenRule (individualne pravidlo pre zamestnanca)
- obsahuje odkaz na rule table

## Department
- ma svoj nazov
- odkaz odkaz na tabulku city

## City
- ma svoj nazov


# Matúš Bystrický - moj debilnicek s pripomienkami pre zadavatelku:
- excel - zamestnanec na riadku 56 a 599 nema vyplnene oddelenie
- excel - zamestnanec na riadku 254 nema vyplnene mesto
- zmenit nazov stlpca z "Pracovisko" na "Mesto"



 
