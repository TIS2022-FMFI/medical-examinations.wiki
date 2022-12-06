Účastníci: Martin Frank, Matúš Kočalka, Peter Briedoň, Matúš Bystrický
Agenda: prejdenie si UI návrhu, excel uploderu, dlasich django CRUD operaciiodstranenie 


# UI návrh:
- Odtsránenie stránky zamestnanci a zlúčenie jej obsahu so stránkou index.
- Upravenie stranky na vytvaranie jednotlivych zamestnancov
- Pri vytvarani zamestnanca sa vyplnia jeho udaje na zaklade toho sa mu priradia potrebne pravidla. Ich prehliadky sa vypisu v zozname pod formularom + uzivatel bude mat moznost pridavat a odoberat dlasie PREHILADKY (nie pravidla) pre konkretneho zamestnanca.
- Prejdenie si stranku prehliadok, uprava prehliadky sa otvori po kliknuti na nazov. pridanie datum poslednej zmeny a datum vytvorenia prehliadky
- Stranky pravidiel: uprava formularu pri vytvarni pravidla, pridanie listu prehlidok v koknkretnom pravidle s moznotou odoberat a pridavat dlasie prehlidaky 

# Login funkcionalita
- Doimplementvane login a logout stranky
- Hotove html
- Hotove views
- Hotove url presmerovania
- Treba pridat funkcionalitu na obnovu hesla cez Email
- Treba mergunt Authentication branche s mainom

# CRUD
- Pridanie examinationType CRUD funkcionality
- Pridanie rule CRUD funkcionality
- Mergnute s mainom
- Treba odstranit localitu z modelu "rule" lokalita bude zahrnuta v nazve, aby bola jednoa struktura s ostatnymi rules, ktore lokalitu nemaju
- Vytvorily sa basic instancie v db do tabuliek Locality a ruleType aby sa mohli povytvarat testovacie instancie v rule



# Excel uploader
- dokoncil som excel uploader
- Matúš Bystrický - moj debilnicek s pripomienkami pre zadavatelku: 
- - v tabulke zamestnacov zmazat alebo opravit neplatne datumy "mal by mať", "21.9.20202", "44537", "44644", "44663", "44748", "44743", "44743", "44663", "44748"
- - presunut stlpec Turnus





















































































