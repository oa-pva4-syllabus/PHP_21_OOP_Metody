# PVA4 - Programování a vývoj aplikací
## Lekce 21: OOP - Metody

## Obsah



### 1 Autopůjčovna - Evidence
Zkopírujte si do repozitáře své hotové řešení z minulého cvičení, na které dneska navážeme.

Ve třídě auto definuj konstruktor. Povinným údajem budou všechny vlastnosti tj. registrační značka, značka a typ vozidla a počet najetých kilometrů. Auto bude vždy volné k půjčení tj. nastav odpovídající atribut na pravdivostní hodnotu.

Vytvoř všechny objekty vozidel, které evidujeme v autopůjčovně.

### 2 Přístupnost
Pro všechny vlastnosti uprav modifikátor přístupu tak, aby nebyla vlastnost editovatelná mimo třídu.

### 3 Gettery a Settery
Ve třídě deklaruj pro všechny vlastnosti gettery a settery. Uprav třídu tak, aby vlastnosti byly výhradně nastavovány nebo vraceny přes get/set metody.

### 4 Půjčení
Deklaruj metodu pro výpůjčku automobilu. Metoda zkontroluje, zda-li je vozidlo volné. Pokud je volné,změní hodnotu atributu, který určuje, zda je vozidlo půjčené a vrátí text návratovou hodnotu boolean. 

- true - vozidlo bylo volné a výpůjčka byla úspěšně provedena
- false - vozidlo bylo obsazeno a nelze vozidlo vypůjčit

### 5 Zápůjčka akce
V programu proveďte pro všechny vozidla výpůjčku. Nasimulujte situaci, že chcete jedno vozidlo vypůjčit dvakrát.
Pro úspěšnou výpůjčku zobrazte uživateli "Vozidlo úspěšně zapůjčeno". Pokud je vozidlo již půjčené, zobrazíte text "Vozidlo není k dispozici".

### 6 Vrácení auta
Deklaruj metodu pro vrácení auta. Při vrácení auta budete od uživatele chtít zadat stav tachometru při vrácení a počet dní, po které zákazník auto používal. Uložte stav tachometru do atributu objektu. Nastav vozidlo jako volné.

Funkce bude vracet cenu za zápůjčku. Pro jednoduchost počítejme, že jednotná cena pro všechna naše vozidla je 2000 Kč/den.

Zobrazte uživateli informativní zprávu, kolik zaplatí za zápůjčku.


## Licence

© Adam Fišer. Zadání cvičení je dostupné pod licencí [CC BY-NC-SA 4.0](LICENSE): uveďte autora a odkaz na zdroj, neužívejte komerčně, odvozená díla šiřte pod stejnou licencí.

Startovací kód a testy jsou pod licencí [MIT](LICENSE-CODE). Vlastní řešení zůstává dílem svého autora.
