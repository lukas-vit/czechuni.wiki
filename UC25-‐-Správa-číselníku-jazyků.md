**Název případu užití**

Správa číselníku jazyků

**Identifikace případu užití**

UC25

**Identifikace obrazovek, které se vztahují k případu užití**

Administration, Administration – Languages, Administration – Language Information

**Cíl případu užití**

Umožnit administrátorovi spravovat jazyky, které jsou akceptované u zájemců o studium.

**Primární aktér(ři)**

Administrátor

**Pomocný aktér(ři)**

**Vstupní podmínky**

Aktér se nachází na jakékoliv obrazovce v administrátorské sekci Administration.

**Výstupní podmínky**

Upravený číselník jazyků.

**Základní scénář – Zaktivnění/zneaktivnění jazyka**

| Krok | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Klikne na tlačítko "Languages” v levém menu. |
| 2   | Systém | Zobrazí obrazovku “Administration – Languages, kde je seznam všech jazyků s možnostmi “EDIT”, “DISABLE”/”ENABLE”. |
| 3   | Aktér | Klikne na tlačítko “DISABLE”/”ENABLE” u konkrétního jazyka, který chce zaktivnit/zneaktivnit. |
| 4   | Systém | Zaktivní/zneaktivní vybraný jazyk. Zůstane na obrazovce “Administration – Languages”, kde se změní zaškrtnutí chckboxu ve sloupci “IS ACTIVE”.  <br>Jednalo-li se o zneaktivnění, tak se daný jazyk již nebude v aplikaci nabízet.<br><br>Zobrazí hlášku o úspěšném provedení operace: Language updated successfully |

**Alternativní scénář AS1 – Úprava stávajícího jazyka**

| Krok | Role | Akce |
| --- | --- | --- |
| 3a1 | Aktér | Klikne na tlačítko “EDIT” nebo na název jazyka u konkrétního jazyka. |
| 3a2 | Systém | Zobrazí obrazovku “Administration – Language Information” kde jsou předvyplněná pole konkrétního jazyka.  <br>Zobrazí:  <br>Name, Code, Is active (boolean) |
| 3a3 | Aktér | Upraví atributy podle potřeby a klikne na tlačítko “SAVE”. |
| 3a4 | Systém | Ověří, že jsou povinné atributy vyplněné. Upraví zvolený jazyk a zůstane na obrazovce “Administration – Language Information”.<br><br>Zobrazí hlášku o úspěšném provedení operace: Language updated successfully |

**Alternativní scénář AS2– Úprava stávajícího jazyka – nevyplnění povinných údajů**

| Krok | Role | Akce |
| --- | --- | --- |
| 3b1 | Aktér | Klikne na tlačítko “EDIT” nebo na název jazyka u konkrétního jazyka. |
| 3b2 | Systém | Zobrazí obrazovku “Administration – Language Information” kde jsou předvyplněná pole konkrétního jazyka.  <br>Zobrazí:  <br>Name, Code, Is active (boolean) |
| 3b3 | Aktér | Odmaže některý z údajů v polích “Name” nebo “Code” a stiskne tlačítko “SAVE”. |
| 3b4 | Systém | Ověří, že jsou povinné atributy vyplněné. Zobrazí chybovou hlášku:  <br>Je-li pole “Name” prázdné zobrazí: The name field is required.<br><br>Je-li pole “Code” prázdné zobrazí:<br><br>The code field is required.<br><br>Zůstane na obrazovce “Administration – Language Information” a neprovede žádné změny. |

**Alternativní scénář AS3 – Úprava stávajícího jazyka – opuštění úpravy**

| Krok | Role | Akce |
| --- | --- | --- |
| 3c1 | Aktér | Klikne na tlačítko “EDIT” nebo na název jazyka u konkrétního jazyka. |
| 3c2 | Systém | Zobrazí obrazovku “Administration – Language Information” kde jsou předvyplněná pole konkrétního jazyka.  <br>Zobrazí:  <br>Name, Code, Is active (boolean) |
| 3c3 | Aktér | Upraví atributy podle potřeby a klikne na jakékoliv tlačítko kromě “SAVE” |
| 3c4 | Systém | Zobrazí modální okno s potvrzením o opuštění úpravy jazyka..  <br>Zobrazí:  <br>Nadpis – Leave editing?<br><br>Text - Are you sure you want to leave this page? All your progress will be lost!<br><br>Tlačítka - CLOSE WINDOW, LEAVE PAGE, X |
| 3c5 | Aktér | Klikne na tlačítko “LEAVE PAGE”. |
| 3c6 | Systém | Neprovede žádné změny s upravovaným jazykem a přesměruje uživatele na příslušnou obrazovku podle stisknutého tlačítka. |

**Alternativní scénář AS4 – Úprava stávajícího jazyka – neopuštění úpravy**

| Krok | Role | Akce |
| --- | --- | --- |
| 3d1 | Aktér | Klikne na tlačítko “EDIT” nebo na název jazyka u konkrétního jazyka. |
| 3d2 | Systém | Zobrazí obrazovku “Administration – Language Information” kde jsou předvyplněná pole konkrétního jazyka.  <br>Zobrazí:  <br>Name, Code, Is active (boolean) |
| 3d3 | Aktér | Upraví atributy podle potřeby a klikne na jakékoliv tlačítko kromě “SAVE” |
| 3d4 | Systém | Zobrazí modální okno s potvrzením o opuštění úpravy jazyka..  <br>Zobrazí:  <br>Nadpis – Leave editing?<br><br>Text - Are you sure you want to leave this page? All your progress will be lost!<br><br>Tlačítka - CLOSE WINDOW, LEAVE PAGE, X |
| 3d5 | Aktér | Klikne na tlačítko “CLOSE WINDOW” nebo “X”. |
| 3d6 | Systém | Neprovede žádné změny s upravovaným jazykem a zůstane na obrazovce “Administration – Language Information”. |