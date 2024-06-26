**Název případu užití**

Správa povinných příloh

**Identifikace případu užití**

UC28

**Identifikace obrazovek, které se vztahují k případu užití**

Administration, Administration – Required Attachments, Administration – Create New Attachment, Administration – Required Attachments Information

**Cíl případu užití**

Umožnit administrátorovi přidávat, ubírat a spravovat přílohy, které jsou povinné pro zájemce o studium při vyplňování přihlášky.

**Primární aktér(ři)**

Administrátor

**Pomocný aktér(ři)**

**Vstupní podmínky**

Aktér se nachází na jakékoliv obrazovce v administrátorské sekci Administration.

**Výstupní podmínky**

Upravený seznam povinných příloh.

**Základní scénář – Přidání nové přílohy**

| Krok | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Klikne na tlačítko "Required attachments” v levém menu. |
| 2   | Systém | Zobrazí obrazovku “Administration – Required Attachments”, kde je seznam všech povinných příloh s možnostmi “EDIT”, “DISABLE”, “DELETE”. |
| 3   | Aktér | Klikne na tlačítko “NEW” v pravém horním rohu. |
| 4   | Systém | Zobrazí obrazovku “Administration – Create New Attachment”.  <br><br/>Atributy k vyplnění:  <br>Name (povinný), Description, Type, Format, Is active (boolean). |
| 5   | Aktér | Vyplní všechny povinné údaje a stiskne tlačítko “SAVE”. |
| 6   | Systém | Ověří, že jsou povinné atributy vyplněné.<br><br>Uloží a založí novou přílohu.  <br>Zůstane na stejné obrazovce a zobrazí informační hlášku o úspěšném založení přílohy: Required attachment updated successfully. |

**Alternativní scénář AS1 – Zaktivnění/zneaktivnění povinné přílohy**

| Krok | Role | Akce |
| --- | --- | --- |
| 3a1 | Aktér | Klikne na tlačítko “DISABLE”/”ENABLE” u konkrétní přílohy, kterou chce zaktivnit/zneaktivnit. |
| 3a2 | Systém | Zneaktivní/zneaktivní vybranou přílohu. Zůstane na obrazovce “Administration – Required Attachments”, kde je zašktrnutý nebo nezaškrtnutý checkbox ve sloupci “IS ACTIVE”.  <br>Jednalo-li se o zneaktivnění, tak se daná příloha již nebude nabízet zájemcům o studium.<br><br>Zobrazí hlášku o úspěšném provedení operace: Required attachment updated successfully |

**Alternativní scénář AS2 – Úprava stávající přílohy**

| Krok | Role | Akce |
| --- | --- | --- |
| 3b1 | Aktér | Klikne tlačítko “EDIT” nebo na název přílohy u konkrétní přílohy, kterou chce upravit. |
| 3b2 | Systém | Otevře obrazovku “Administration – Required Attachments Information”, kde jsou předvyplněné atributy “Name”, “Description”, “Type”, “Is active” (boolean). |
| 3b2 | Aktér | Upraví atributy podle potřeby a klikne na tlačítko “SAVE”. |
| 3b4 | Systém | Ověří, že jsou povinné atributy vyplněné.<br><br>Upraví zvolenou přílohu, zůstane na stejné obrazovce.<br><br>Zobrazí informační hlášku o úspěšném provedení operace: Required attachment updated successfully. |

**Alternativní scénář AS3 – Odstranění přílohy**

| Krok | Role | Akce |
| --- | --- | --- |
| 3c1 | Aktér | Klikne na tlačítko “DELETE” u konkrétní přílohy, kterou chce odstranit. |
| 3c2 | Systém | Zobrazí modální okno s potvrzením o odstranění.  <br>Zobrazí:  <br>Nadpis - Delete confirmation<br><br>Text - Are you sure you want to delete this item?<br><br>Tlačítka - CLOSE WINDOW, DELETE, X |
| 3c3 | Aktér | Klikne na tlačítko “DELETE”. |
| 3c4 | Systém | Odstraní danou přílohu, vymaže ji z databáze a zobrazí obrazovku “Administration – Required Attachments”.<br><br>Zobrazí hlášku o úspěšním provedení operace: Required attachment deleted successfully |

**Alternativní scénář AS4 - Opuštění odstranění přílohy**

| Krok | Role | Akce |
| --- | --- | --- |
| 3d1 | Aktér | Klikne na tlačítko “DELETE” u konkrétní přílohy, kterou chce odstranit. |
| 3d2 | Systém | Zobrazí modální okno s potvrzením o odstranění.  <br>Zobrazí:  <br>Nadpis - Delete confirmation<br><br>Text - Are you sure you want to delete this item?<br><br>Tlačítka - CLOSE WINDOW, DELETE, X |
| 3d3 | Aktér | Klikne na tlačítko “CLOSE WINDOW” nebo “X”. |
| 3d4 | Systém | Neprovede žádnou změnu a zobrazí obrazovku “Administration – Required Attachments”. |

**Alternativní scénář AS5 - Nevyplnění jména přílohy**

| Krok | Role | Akce |
| --- | --- | --- |
| 5e1 | Aktér | Nevyplní při zakládání pole “Name” a stiskne tlačítko “SAVE”. |
| 5e2 | Systém | Ověří, že jsou povinné atributy vyplněné.<br><br>Zobrazí chybovou hlášku:<br><br>The name field is required.  <br>Zůstane na obrazovce “Administration – Create New Attachment”. |

**Alternativní scénář AS6 - Opuštění zakládání nové přílohy**

| Krok | Role | Akce |
| --- | --- | --- |
| 5f1 | Aktér | Vyplní alespoň jedno pole a klikne na libovolné tlačítko (kromě tlačítka “SAVE”). |
| 5f2 | Systém | Zobrazí modální okno s potvrzením o opuštění stránky.  <br>Zobrazí:  <br>Nadpis - Leave editing?<br><br>Text - Are you sure you want to leave this page? All your progress will be lost!<br><br>Tlačítka - CLOSE WINDOW, LEAVE PAGE, X |
| 5f3 | Aktér | Klikne na tlačítko “LEAVE PAGE”. |
| 5f4 | Systém | Neuloží novou službu. Přesměruje uživatele podle stisknutého tlačítka. |

**Alternativní scénář AS7 - Neopuštění zakládání nové služby**

| Krok | Role | Akce |
| --- | --- | --- |
| 5g1 | Aktér | Vyplní alespoň jedno pole a klikne na libovolné tlačítko (kromě tlačítka “SAVE”). |
| 5g2 | Systém | Zobrazí modální okno s potvrzením o opuštění stránky.  <br>Zobrazí:  <br>Nadpis - Leave editing?<br><br>Text - Are you sure you want to leave this page? All your progress will be lost!<br><br>Tlačítka - CLOSE WINDOW, LEAVE PAGE, X |
| 5g3 | Aktér | Klikne na tlačítko “CLOSE WINDOW” nebo “X”. |
| 5g4 | Systém | Neprovede žádnou změnu, zůstane na obrazovce “Administration – Create New Attachment”. |