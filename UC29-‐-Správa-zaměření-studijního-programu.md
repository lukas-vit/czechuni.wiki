**Název případu užití**

Správa zaměření studijních programů

**Identifikace případu užití**

UC29

**Identifikace obrazovek, které se vztahují k případu užití**

Administration, Administration – Fields of Study, Administration – Field of Study Information
**Cíl případu užití**

Umožnit administrátorovi přidávat, ubírat a spravovat zaměření programů, do kterých spadají jednotlivé studijní programy.

**Primární aktér(ři)**

Administrátor

**Pomocný aktér(ři)**

**Vstupní podmínky**

Aktér se nachází na jakékoliv obrazovce v administrátorské sekci Administration.  

**Výstupní podmínky**

Upravený seznam studijních zaměření.

**Základní scénář - přidání nového zaměření**

| Krok | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Klikne na tlačítko "Fields of study” v levém menu. |
| 2   | Systém | Zobrazí obrazovku “Administration – Fields of Study”, kde je seznam všech povinných příloh s možnostmi “EDIT”, “DISABLE”, “DELETE”. |
| 3   | Aktér | Klikne na tlačítko “NEW” v pravém horním rohu. |
| 4   | Systém | Zobrazí obrazovku “Administration – Field of Study Information”, kde jsou dvě záložky “Field of study” a “Field of study programmes”  <br>Zobrazí záložku “Field of Study”  <br>Atributy k vyplnění:  <br>Name (povinný), Description, Choose Programme (kde se rovnou přiřazují programy, které do daného zaměření spadají) |
| 5   | Aktér | Vyplní všechny povinné údaje a stiskne tlačítko “ADD”. |
| 6   | Systém | Ověří, že jsou povinné atributy vyplněné.<br><br>Uloží a založí nové zaměření.  <br>Zůstane na stejné obrazovce a zobrazí informační hlášku o úspěšném založení zaměření: Category created successfully. |

**Alternativní scénář AS1 –Zaktivnění/zneaktivnění zaměření**

<table><tbody><tr><th><p>Krok</p></th><th><p>Role</p></th><th><p>Akce</p></th></tr><tr><td><p>3a1</p></td><td><p>Aktér</p></td><td><p>Klikne na tlačítko “DISABLE”/”ENABLE” u konkrétního zaměření, které chce zaktivnit/zneaktivnit.</p></td></tr><tr><td><p>3a2</p></td><td><p>Systém</p></td><td><p>Zneaktivní/zneaktivní vybrané zaměření. Zůstane na obrazovce “Administration – Fields of Study”, kde je zašktrnutý nebo nezaškrtnutý checkbox ve sloupci “IS ACTIVE”.<br>Jednalo-li se o zneaktivnění, tak se dané zaměření již nebude nabízet v aplikaci a programy, které do zaměření spadaly již do něj nebudou spadat.<br>Zobrazí hlášku o úspěšném provedení operace.</p><ul><li>Jednalo-li se o zneaktivnění zobrazí: Category disabled successfully</li><li>Jednalo-li se o zaktivnění zobrazí: Category enabled successfully</li></ul></td></tr></tbody></table>

**Alternativní scénář AS2 – Úprava stávajícího zaměření**

| Krok | Role | Akce |
| --- | --- | --- |
| 3b1 | Aktér | Klikne tlačítko “EDIT” nebo na název u konkrétního zaměření, které chce upravit. |
| 3b2 | Systém | Zobrazí obrazovku “Administration – Field of Study Information”, kde jsou dvě záložky “Field of study” a “Field of study programmes” s předvyplněnými údaji.  <br>Zobrazí záložku “Field of Study”.  <br>Atributy k vyplnění:  <br>Name (povinný), Description, Choose Programme (kde se rovnou přiřazují programy, které do daného zaměření spadají) |
| 3b2 | Aktér | Upraví atributy podle potřeby a klikne na tlačítko “SAVE”. |
| 3b4 | Systém | Ověří, že jsou povinné atributy vyplněné.<br><br>Upraví zvolené zaměření, zůstane na stejné obrazovce a zobrazí informační hlášku o úspěšné úpravě přílohy: Category updated successfully. |

**Alternativní scénář AS3 – Odstranění zaměření**

| Krok | Role | Akce |
| --- | --- | --- |
| 3c1 | Aktér | Klikne na tlačítko “DELETE” u konkrétního zaměření, které chce odstranit. |
| 3c2 | Systém | Zobrazí modální okno s potvrzením o odstranění.  <br>Zobrazí:  <br>Nadpis - Delete confirmation<br><br>Text - Are you sure you want to delete this item?<br><br>Tlačítka - CLOSE WINDOW, DELETE, X |
| 3c3 | Aktér | Klikne na tlačítko “DELETE”. |
| 3c4 | Systém | Odstraní dané zaměření, vymaže ho z databáze a zobrazí obrazovku “Administration – Fields of Study”. Dané zaměření se již nebude nabízet v aplikaci a programy, které do zaměření spadaly již do něj nebudou spadat.<br><br>Zobrazí hlášku o úspěšném provedení operace: Category deleted successfully |

**Alternativní scénář AS4 - Opuštění odstranění zaměření**

| Krok | Role | Akce |
| --- | --- | --- |
| 3d1 | Aktér | Klikne na tlačítko “DELETE” u konkrétního zaměření, které chce odstranit. |
| 3d2 | Systém | Zobrazí modální okno s potvrzením o odstranění.  <br>Zobrazí:  <br>Nadpis - Delete confirmation<br><br>Text - Are you sure you want to delete this item?<br><br>Tlačítka - CLOSE WINDOW, DELETE, X |
| 3d3 | Aktér | Klikne na tlačítko “CLOSE WINDOW” nebo “X”. |
| 3d4 | Systém | Neprovede žádnou změnu a zobrazí obrazovku “Administration – Fields of Study". |

**Alternativní scénář AS5 - Nevyplnění jména zaměření**

| Krok | Role | Akce |
| --- | --- | --- |
| 5e1 | Aktér | Nevyplní při zakládání pole “Name” a stiskne tlačítko “ADD”. |
| 5e2 | Systém | Ověří, že jsou povinné atributy vyplněné.<br><br>Zobrazí chybovou hlášku:<br><br>The name field is required.  <br>Zůstane na obrazovce “Administration – Field of Study Information”. |

**Alternativní scénář AS6 - Opuštění zakládání nového zaměření**

**Alternativní scénář AS6 - Opuštění zakládání nového zaměření**

| Krok | Role | Akce |
| --- | --- | --- |
| 5f1 | Aktér | Vyplní alespoň jedno pole a klikne na libovolné tlačítko (kromě tlačítka “ADD”). |
| 5f2 | Systém | Zobrazí modální okno s potvrzením o opuštění stránky.  <br>Zobrazí:  <br>Nadpis - Leave editing?<br><br>Text - Are you sure you want to leave this page? All your progress will be lost!<br><br>Tlačítka - CLOSE WINDOW, LEAVE PAGE, X |
| 5f3 | Aktér | Klikne na tlačítko “LEAVE PAGE”. |
| 5f4 | Systém | Neuloží nové zaměření. Přesměruje uživatele podle stisknutého tlačítka. |

**Alternativní scénář AS7 - Neopuštění zakládání nové služby**

| Krok | Role | Akce |
| --- | --- | --- |
| 5g1 | Aktér | Vyplní alespoň jedno pole a klikne na libovolné tlačítko (kromě tlačítka “SAVE”). |
| 5g2 | Systém | Zobrazí modální okno s potvrzením o opuštění stránky.  <br>Zobrazí:  <br>Nadpis - Leave editing?<br><br>Text - Are you sure you want to leave this page? All your progress will be lost!<br><br>Tlačítka - CLOSE WINDOW, LEAVE PAGE, X |
| 5g3 | Aktér | Klikne na tlačítko “CLOSE WINDOW” nebo “X”. |
| 5g4 | Systém | Neprovede žádnou změnu, zůstane na obrazovce “Administration – Field of Study Information”. |