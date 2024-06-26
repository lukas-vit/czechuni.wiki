**Název případu užití**

Správa číselníku národností

**Identifikace případu užití**

UC24

**Identifikace obrazovek, které se vztahují k případu užití**

Administration, Administration – Nationalities, Administration – Nationality Information

**Cíl případu užití**

Umožnit administrátorovi spravovat národnosti, které jsou akceptované u zájemců o studium.

**Primární aktér(ři)**

Administrátor

**Pomocný aktér(ři)**

**Vstupní podmínky**

Aktér se nachází na jakékoliv obrazovce v administrátorské sekci Administration.

**Výstupní podmínky**

Upravený číselník národností.

**Základní scénář - Zaktivnění/zneaktivnění národnosti**

| Krok | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Klikne na tlačítko "Nationalities” v levém menu. |
| 2   | Systém | Zobrazí obrazovku “Administration – Nationalities, kde je seznam všech národností s možnostmi “EDIT”, “DISABLE”/”ENABLE”. |
| 3   | Aktér | Klikne na tlačítko “DISABLE”/”ENABLE” u konkrétní národnosti, kterou chce zaktvnit/zneaktivnit. |
| 4   | Systém | Zaktivní/zneaktivní vybranou národnost. Zůstane na obrazovce “Administration – Nationalities”, kde se změní zaškrtnutí chckboxu ve sloupci “IS ACTIVE”.  <br>Jednalo-li se o zneaktivnění, tak se daná národnost již nebude v aplikaci nabízet.<br><br>Zobrazí hlášku o úspěšném provedení operace: Nationality updated successfully |

**Alternativní scénář AS1 – Úprava stávající národnosti**

| Krok | Role | Akce |
| --- | --- | --- |
| 3a1 | Aktér | Klikne na tlačítko “EDIT” nebo na název u konkrétní národnosti, kterou chce upravit. |
| 3a2 | Systém | Zobrazí obrazovku “Administration – Nationality Information”, kde jsou předvyplněná pole konkrétní národnosti.  <br>Zobrazí:  <br>Name, Code, IS active (bolean) |
| 3a3 | Aktér | Upraví atributy podle potřeby a klikne na tlačítko “SAVE”. |
| 3a4 | Systém | Ověří, že jsou povinné atributy vyplněné. Upraví národnost a zůstane na stejné obrazovce.<br><br>Zobrazí hlášku o úspěšném provedení operace: Nationality updated successfully |

**Alternativní scénář AS2 – Úprava stávající národnosti – nevyplnění povinných údajů**

| Krok | Role | Akce |
| --- | --- | --- |
| 3b1 | Aktér | Klikne na tlačítko “EDIT” nebo na název u konkrétní národnosti, kterou chce upravit. |
| 3b2 | Systém | Zobrazí obrazovku “Administration – Nationality Information” kde jsou předvyplněná pole konkrétní národnosti.  <br>Zobrazí:  <br>Name, Code, Is active (bolean) |
| 3b3 | Aktér | Odmaže některý z údajů v polích “Name” nebo “Code” a stiskne tlačítko “SAVE”. |
| 3b4 | Systém | Ověří, že jsou povinné atributy vyplněné. Zobrazí chybovou hlášku:  <br>Je-li pole “Name” prázdné zobrazí: The name field is required.<br><br>Je-li pole “Code” prázdné zobrazí:<br><br>The code field is required.<br><br>Zůstane na obrazovce “Administration – Nationality Information” a neprovede žádné změny. |

**Alternativní scénář AS3 – Úprava stávající národnosti – opuštění úpravy**

| Krok | Role | Akce |
| --- | --- | --- |
| 3c1 | Aktér | Klikne na tlačítko “EDIT” nebo na název u konkrétní národnosti, kterou chce upravit. |
| 3c2 | Systém | Zobrazí obrazovku “Administration – Nationality Information” kde jsou předvyplněná pole konkrétní národnosti.  <br>Zobrazí:  <br>Name, Code, Is active (bolean) |
| 3c3 | Aktér | Upraví atributy podle potřeby a klikne na jakékoliv tlačítko kromě “SAVE”. |
| 3c4 | Systém | Zobrazí modální okno s potvrzením o opuštění úpravy jazyka.  <br>Zobrazí:  <br>Nadpis – Leave editing?<br><br>Text - Are you sure you want to leave this page? All your progress will be lost!<br><br>Tlačítka - CLOSE WINDOW, LEAVE PAGE, X |
| 3c5 | Aktér | Klikne na tlačítko “LEAVE PAGE”. |
| 3c6 | Systém | Neprovede žádné změny s upravovanou národností a přesměruje uživatele na příslušnou obrazovku podle stisknutého tlačítka. |

**Alternativní scénář AS4 – Úprava stávajícího jazyka – neopuštění úpravy**

| Krok | Role | Akce |
| --- | --- | --- |
| 3d1 | Aktér | Klikne na tlačítko “EDIT” nebo na název u konkrétní národnosti, kterou chce upravit. |
| 3d2 | Systém | Zobrazí obrazovku “Administration – Nationality Information” kde jsou předvyplněná pole konkrétní národnosti.  <br>Zobrazí:  <br>Name, Code, Is active (bolean) |
| 3d3 | Aktér | Upraví atributy podle potřeby a klikne na jakékoliv tlačítko kromě “SAVE”. |
| 3d4 | Systém | Zobrazí modální okno s potvrzením o opuštění úpravy jazyka..  <br>Zobrazí:  <br>Nadpis – Leave editing?<br><br>Text - Are you sure you want to leave this page? All your progress will be lost!<br><br>Tlačítka - CLOSE WINDOW, LEAVE PAGE, X |
| 3d5 | Aktér | Klikne na tlačítko “CLOSE WINDOW” nebo “X”. |
| 3d6 | Systém | Neprovede žádné změny s upravovaným jazykem a zůstane na obrazovce “Administration – Nationality Information”. |