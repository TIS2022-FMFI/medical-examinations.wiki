Účastníci: Matúš Bystrický, Peter Briedoň, Matúš Kočalka

# Agenda:
* konzultácia spravenej práce
* plánovanie následujúcej implementácie

# Priebeh:

# excelParser:
- python script na čítanie a ukladanie dát z pôvodných excelov.
- bude vyuzivat v djangu uz implementovné moduly.
- dalej potrebujeme vyuzivat kniznicu na citanie excelu: openpyxl. musime zistit ci si ju mozu nainstalovat na serveri
- potrebujeme jemne zmenit strukturu exeloveho suboru zamestnanci%prehliadky.xls. Potrebujeme presunut stlpec "Turnus" do predu, niekde pred stlpec "Datum poslednej prehliadky".
- nebudu si uz dalej menit nazvy v stlpcov v exceli. musia byt uniformne, pevne dane, aby ich script vedel rozpoznat.

# component diagram:
- v priebehu tvorby, zatial vyzera dobre
- developer bojuje s editorom

# implementacia CRUD operacii v djangu modulu employee:
- moznost prehliadat zoznam vsetkyzch zamestnancov
- moznost prezriet konkretne, detailne jedneho zamestnanca
- moznost pridat, upravit, mazat zamestnancov
- url routing pre aplikaciu employee
- jednoduche html templates

# Django general templates:
- pridanie priecinku templates s dvmi subormi general.html a navigation.html 
- uprava settings aby vedel nast spominany priecinok

# DOBUDUCNA: 
- treba upratať git
- pokracovat v implementacii, potrebujeme dalsie CRUD operacie pre zvysne moduly. Staci uz iba pokracovat v style employee
- implementacia login usera
