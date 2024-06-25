**Název případu užití**

Správa doplňkových služeb

**Identifikace případu užití**

UC13

**Identifikace obrazovek, které se vztahují k případu užití**

Administration, Administration – Additional Services, Administration – Create New Service, Administration – Service Information, Administration - Clone Service

**Cíl případu užití**

Umožnit administrátorovi založit a spravovat doplňkové služby, o které může zájemce o studium žádat při vyplňování přihlášky.

**Primární aktér(ři)**

Administrátor

**Pomocný aktér(ři)**

**Vstupní podmínky**

Aktér se nachází na jakékoliv obrazovce v administrátorské sekci Administration.

**Výstupní podmínky**

Upravený seznam doplňkových služeb.

**Základní scénář – Přidání nové služby**

| Krok | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Klikne na tlačítko "Additional services” v levém menu. |
| 2   | Systém | Zobrazí obrazovku “Administration – Additional Services”, kde je seznam všech doplňkových služeb s možnostmi “EDIT”, “CLONE”, “DISABLE”/”ENABLE”, “DELETE”. |
| 3   | Aktér | Klikne na tlačítko “NEW”. |
| 4   | Systém | Zobrazí obrazovku “Administration – Create New Service”.  <br><br/>Povinné atributy k vyplnění:  <br>Name, Code, Price, Description, Is active (checkbox) |
| 5   | Aktér | Vyplní všechny povinné údaje a stiskne tlačítko “SAVE”. |
| 6   | Systém | Ověří, že jsou povinné atributy vyplněné.<br><br>Uloží a založí novou službu.  <br>Zobrazí obrazovku “Administration – Additional Services”, kde je přidaná nová služba.<br><br>Systém zobrazí hlášku o úspěšném provedení operace: Service updated successfully |

**Alternativní scénář AS1 - Klonování služby**

| Krok | Role | Akce |
| --- | --- | --- |
| 3a1 | Aktér | Klikne na tlačítko "CLONE” u služby, kterou by chtěl naklonovat. |
| 3a2 | Systém | Zobrazí obrazovku “Administration - Clone Service”  <br>Zobrazí:  <br>Name, Price, Description, Is active (checkbox) |
| 3a3 | Aktér | Vyplní všechny povinné údaje a stiskne tlačítko “SAVE”. |
| 3a4 | Systém | Ověří, že jsou povinné atributy vyplněné.<br><br>Založí novou službu a zobrazí obrazovku “Administration – Additional Services”.<br><br>Systém zobrazí hlášku o úspěšném provedení operace: Service updated successfully |

**Alternativní scénář AS2 - Zneaktivnění/zneaktivnění doplňkové služby**

| Krok | Role | Akce |
| --- | --- | --- |
| 3b1 | Aktér | Klikne na tlačítko “DISABLE”/”ENABLE” u konkrétní služby, kterou chce zneaktivnit nebo zaktivnit. |
| 3b2 | Systém | Zneaktivní vybranou službu. Zůstane na obrazovce “Additional services”, kde je zašktrnutý nebo nezaškrtnutý checkbox ve sloupci “IS ACTIVE”.  <br>Zneaktivněná služba se již nebude nabízet zájemcům o studium.<br><br>Systém zobrazí hlášku o úspěšném provedení operace: Service updated successfully |

**Alternativní scénář AS3 - Úprava stávající služby**

| Krok | Role | Akce |
| --- | --- | --- |
| 3c1 | Aktér | Klikne na tlačítko “EDIT” u konkrétní služby, kterou chce upravit nebo klikne na název služby. |
| 3c2 | Systém | Otevře obrazovku “Administration – Service Information”, kde jsou předvyplněné atributy “Name”, “Price”, “Description” a “Is active”. |
| 3c3 | Aktér | Upraví atributy podle potřeby a klikne na tlačítko “SAVE”. |
| 3c4 | Systém | Ověří, že jsou povinné atributy vyplněné.<br><br>Upraví zvolenou službu a zůstane na stejné obrazovce.<br><br>Systém zobrazí hlášku o úspěšném provedení operace: Service updated successfully |

**Alternativní scénář AS4 - Odstranění služby**

| Krok | Role | Akce |
| --- | --- | --- |
| 3d1 | Aktér | Klikne na tlačítko “DELETE” u konkrétní služby, kterou chce odstranit. |
| 3d2 | Systém | Zobrazí modální okno s potvrzením o odstranění.  <br>Zobrazí:  <br>Nadpis - Delete confirmation<br><br>Text - Are you sure you want to delete this item?<br><br>Tlačítka - CLOSE WINDOW, DELETE, X |
| 3d3 | Aktér | Klikne na tlačítko “DELETE”. |
| 3d4 | Systém | Odstraní danou službu, vymaže ji z databáze a zobrazí obrazovku “Administration – Additional Services”.<br><br>Systém zobrazí hlášku o úspěšném provedení operace: Service deleted successfully |

**Alternativní scénář AS5 - Opuštění odstranění služby**

| Krok | Role | Akce |
| --- | --- | --- |
| 3e1 | Aktér | Klikne na tlačítko “DELETE” u konkrétní služby, kterou chce odstranit. |
| 3e2 | Systém | Zobrazí modální okno s potvrzením o odstranění.  <br>Zobrazí:  <br>Nadpis - Delete confirmation<br><br>Text - Are you sure you want to delete this item?<br><br>Tlačítka - CLOSE WINDOW, DELETE, X |
| 3e3 | Aktér | Klikne na tlačítko “CLOSE WINDOW” nebo “X”. |
| 3e4 | Systém | Neprovede žádnou změnu a zobrazí obrazovku “Administration – Additional Services”. |

**Alternativní scénář AS6 - Nevyplnění jména služby**

| Krok | Role | Akce |
| --- | --- | --- |
| 5f1 | Aktér | Nevyplní při zakládání pole “Name” a stiskne tlačítko “SAVE”. |
| 5f2 | Systém | Ověří, že jsou povinné atributy vyplněné.<br><br>Zobrazí chybovou hlášku:<br><br>The name field is required.  <br>Zůstane na obrazovce “Administration – Create New Service” |

**Alternativní scénář AS7 - Chybný formát ceny**

| Krok | Role | Akce |
| --- | --- | --- |
| 5g1 | Aktér | Zadá do pole “Price” záporné číslo nebo nulu nebo řetězec co není číslo. |
| 5g2 | Systém | Ověří, že jsou povinné atributy vyplněné.<br><br>Zobrazí chybovou hlášku:<br><br>The price field is invalid.  <br>Zůstane na obrazovce “Administration – Create New Service” |

**Alternativní scénář AS8 - Opuštění zakládání nové služby**

| Krok | Role | Akce |
| --- | --- | --- |
| 5h1 | Aktér | Vyplní alespoň jedno pole a klikne na libovolné tlačítko (kromě tlačítka “SAVE”). |
| 5h2 | Systém | Zobrazí modální okno s potvrzením o opuštění stránky.  <br>Zobrazí:  <br>Nadpis - Leave editing?<br><br>Text - Are you sure you want to leave this page? All your progress will be lost!<br><br>Tlačítka - CLOSE WINDOW, LEAVE PAGE, X |
| 5h3 | Aktér | Klikne na tlačítko “LEAVE PAGE”. |
| 5h4 | Systém | Přesměruje uživatele podle stisknutého tlačítka. |

**Alternativní scénář AS9 - Neopuštění zakládání nové služby**

| Krok | Role | Akce |
| --- | --- | --- |
| 5i1 | Aktér | Vyplní alespoň jedno pole a klikne na libovolné tlačítko (kromě tlačítka “SAVE”). |
| 5i2 | Systém | Zobrazí modální okno s potvrzením o opuštění stránky.  <br>Zobrazí:  <br>Nadpis - Leave editing?<br><br>Text - Are you sure you want to leave this page? All your progress will be lost!<br><br>Tlačítka - CLOSE WINDOW, LEAVE PAGE, X |
| 5i3 | Aktér | Klikne na tlačítko “CLOSE WINDOW” nebo “X”. |
| 5i4 | Systém | Neprovede žádnou změnu, zůstane na obrazovce “Administration – Create New Service”. |