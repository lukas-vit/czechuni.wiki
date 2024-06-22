**Název případu užití**

Správa profilu vysoké školy

**Identifikace případu užití**

UC15

**Identifikace obrazovek, které se vztahují k případu užití**

Administration, Universities, About University

**Cíl případu užití**

Umožnit administrátorovi přidávat, ubírat a spravovat přílohy, které jsou povinné pro zájemce o studium při vyplňování přihlášky.

**Primární aktér(ři)**

Administrátor, správce studijních programů, správce vysoké školy

**Pomocný aktér(ři)**

**Vstupní podmínky**

Aktér se nachází na jakékoliv obrazovce v administrátorské sekci Administration.

**Výstupní podmínky**

Upravený profil vysoké školy.

**Základní scénář - Administrátor a Správce studijních programů**

| Krok | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Klikne na tlačítko “Universities” v levém menu. |
| 2   | Systém | Zobrazí obrazovku “Universities”, kde je seznam vysokých škol. |
| 3   | Aktér | Klikne na tlačítko “EDIT” u vysoké školu, jejíž profil chce upravit. |
| 4   | Systém | Zobrazí stránku “About University”, kde jsou v první záložce všechny atributy vysoké školy, které může uživatel upravit a v druhé záložce jsou přiřazené studijní programy.

Atributy Povinné:
About University, University Name, University Type, University Email, University Phone, University Website, University City, University Street and Number, University Zip Code,  
Atributy nepovinné:
University Location Map, Number of University Programmes, Number of Students each Year, Date of University Foundation, Facebook link, Instagram link, X (Twitter) link, Youtube link, LinkedIn link, Header Image, Logo image Instagram link, X (Twitter) link, Youtube link, LinkedIn link, Logo image. |
| 5   | Aktér | Upraví potřebné atributy a stiskne tlačítko “SAVE”. |
| 6   | Systém | Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát. 
Uloží a upraví profil vysoké školy. 
Zobrazí obrazovku “Universities”
Zobrazí informační hlášku o úspěšném provedení operace: University updated successfully. |

**Základní scénář - Správce vysoké školy**
| Krok | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Klikne na tlačítko “University Profile” v levém menu. |
| 2   | Systém | Zobrazí stránku “About University”, kde jsou v první záložce všechny atributy vysoké školy, které může uživatel upravit.

Atributy Povinné:
About University, University Name, University Type, University Email, University Phone, University Website, University City, University Street and Number, University Zip Code,  
Atributy nepovinné:
University Location Map, Number of University Programmes, Number of Students each Year, Date of University Foundation, Facebook link, Instagram link, X (Twitter) link, Youtube link, LinkedIn link, Header Image, Logo image Instagram link, X (Twitter) link, Youtube link, LinkedIn link, Logo image. |
| 3   | Aktér | Upraví potřebné atributy a stiskne tlačítko “SAVE”. |
| 4   | Systém | Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát. 
Uloží a upraví profil vysoké školy. 
Zobrazí obrazovku “Universities”
Zobrazí informační hlášku o úspěšném provedení operace: University updated successfully.|


**Alternativní scénář AS1 – Zobrazení náhledu před uložením**

| Krok | Role | Akce |
| --- | --- | --- |
| 5a1 | Aktér | Vyplní potřebné atributy a stiskne tlačítko “PREVIEW”. |
| 5a2 | Systém | Zobrazí v novém okně náhled toho, jak bude vypadat stránka “University Profile” pro upravený profil. |

**Alternativní scénář AS2 – Nevyplnění všech povinných údajů**

| Krok | Role | Akce |
| --- | --- | --- |
| 3c1 | Aktér | Nechá některý z povinných atributů nevyplněný a stiskne tlačítko “SAVE”. |
| 3c2 | Systém |Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát. 
Neprovede žádné změny a zůstane na stejné obrazovce
Zobrazí chybovou hlášku.
•	Není-li vyplněno pole University Description zobrazí: The University Description field is required.
•	Není-li vyplněno pole University Name zobrazí: The University Neme field is Required.
•	Není-li vyplněno pole University Type zobrazí: The University Type field is required.
•	Není-li vyplněno pole University Email zobrazí: The email field must be a valid email address.
•	Není-li vyplněno pole University Phone zobrazí: The phone field format is invalid.
•	Není-li vyplněno pole University Website zobrazí: The website field must be a valid URL.
•	Není-li vyplněno pole University City zobrazí: The University City field is required.
•	Není-li vyplněno pole University Street and Number zobrazí: The University Street and Number field is required.
•	Není-li vyplněno pole University Zip Code zobrazí: The University Zip Code field is required.
 |

**Alternativní scénář AS4 - Opuštění odstranění přílohy**

| Krok | Role | Akce |
| --- | --- | --- |
| 3d1 | Aktér | Klikne na tlačítko “DELETE” u konkrétní přílohy, kterou chce odstranit. |
| 3d2 | Systém | Zobrazí modální okno s potvrzením o odstranění.  <br>Zobrazí:  <br>Nadpis - Delete confirmation<br><br>Text - Are you sure you want to delete this item?<br><br>Tlačítka - CLOSE WINDOW, DELETE, X |
| 3d3 | Aktér | Klikne na tlačítko “CLOSE WINDOW” nebo “X”. |
| 3d4 | Systém | Neprovede žádnou změnu a zobrazí obrazovku “Additional Services”. |

**Alternativní scénář AS5 - Nevyplnění jména přílohy**

| Krok | Role | Akce |
| --- | --- | --- |
| 5e1 | Aktér | Nevyplní při zakládání pole “Name” a stiskne tlačítko “SAVE”. |
| 5e2 | Systém | Ověří, že jsou povinné atributy vyplněné.<br><br>Zobrazí chybovou hlášku:<br><br>The name field is required.  <br>Zůstane na obrazovce “Cerate new attachment”. |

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
| 5g4 | Systém | Neprovede žádnou změnu, zůstane na obrazovce “Create new attachment”. |