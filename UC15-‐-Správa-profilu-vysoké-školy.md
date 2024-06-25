**Název případu užití**

Správa profilu vysoké školy

**Identifikace případu užití**

UC15

**Identifikace obrazovek, které se vztahují k případu užití**

Administration, Administration – Universities, Administration – About University

**Cíl případu užití**

Umožnit administrátorovi přidávat, ubírat a spravovat přílohy, které jsou povinné pro zájemce o studium při vyplňování přihlášky.

**Primární aktér(ři)**

Administrátor, správce studijních programů, správce vysoké školy

**Pomocný aktér(ři)**

**Vstupní podmínky**

Aktér se nachází na jakékoliv obrazovce v administrátorské sekci Administration.

**Výstupní podmínky**

Upravený profil vysoké školy.

**Základní scénář - Administrátor a správce studijních programů**

| <sub>Krok</sub> | <sub>Role</sub> | <sub>Akce</sub> |
| --- | --- | --- |
| 1 | Aktér | Klikne na tlačítko “Universities” v levém menu. |
| 2 | Systém | Zobrazí obrazovku “Administration – Universities”, kde je seznam vysokých škol. |
| 3 | Aktér | Klikne na tlačítko “EDIT” u vysoké školu, jejíž profil chce upravit. |
| 4 | Systém | Zobrazí stránku “Administration – About University”, kde jsou v první záložce všechny atributy vysoké školy, které může uživatel upravit a v druhé záložce jsou přiřazené studijní programy.  <br><br/>Atributy Povinné:<br><br>About University, University Name, University Type, University Email, University Phone, University Website, University City, University Street and Number, University Zip Code,  <br>Atributy nepovinné:  <br>University Location Map, Number of University Programmes, Number of Students each Year, Date of University Foundation, Facebook link, Instagram link, X (Twitter) link, Youtube link, LinkedIn link, Header Image, Logo image Instagram link, X (Twitter) link, Youtube link, LinkedIn link, Logo image. |
| 5 | Aktér | Upraví potřebné atributy a stiskne tlačítko “SAVE”. |
| 6 | Systém | Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.<br><br><sub>Uloží a upraví profil vysoké školy.  <br>Zobrazí obrazovku “Administration – Universities”<br><br><sub>Zobrazí informační hlášku o úspěšném provedení operace: University updated successfully. |

**Základní scénář - Správce vysoké školy**

| Krok | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Klikne na tlačítko “University Profile” v levém menu. |
| 2   | Systém | Zobrazí stránku “Administration – About University”, kde jsou v první záložce všechny atributy vysoké školy, které může uživatel upravit.  <br><br/>Atributy Povinné:<br><br>About University, University Name, University Type, University Email, University Phone, University Website, University City, University Street and Number, University Zip Code,  <br>Atributy nepovinné:  <br>University Location Map, Number of University Programmes, Number of Students each Year, Date of University Foundation, Facebook link, Instagram link, X (Twitter) link, Youtube link, LinkedIn link, Header Image, Logo image Instagram link, X (Twitter) link, Youtube link, LinkedIn link, Logo image. |
| 3   | Aktér | Upraví potřebné atributy a stiskne tlačítko “SAVE”. |
| 4   | Systém | Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.<br><br>Uloží a upraví profil vysoké školy.  <br>Zobrazí obrazovku “Administration – Universities”<br><br>Zobrazí informační hlášku o úspěšném provedení operace: University updated successfully. |

**Alternativní scénář AS1 – Zobrazení náhledu před uložením**

| Krok | Role | Akce |
| --- | --- | --- |
| 5a1 | Aktér | Vyplní potřebné atributy a stiskne tlačítko “PREVIEW”. |
| 5a2 | Systém | Zobrazí v novém okně náhled toho, jak bude vypadat stránka “University Profile” pro upravený profil. |

**Alternativní scénář AS2 – Nevyplnění všech povinných údajů**

<table><tbody><tr><th><p>Krok</p></th><th><p>Role</p></th><th><p>Akce</p></th></tr><tr><td><p>5b1</p></td><td><p>Aktér</p></td><td><p>Nechá některý z povinných atributů nevyplněný a stiskne tlačítko “SAVE”.</p></td></tr><tr><td><p>5b2</p></td><td><p>Systém</p></td><td><p>Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.<br>Neprovede žádné změny a zůstane na stejné obrazovce</p><p>Zobrazí chybovou hlášku.</p><ul><li>Není-li vyplněno pole University Description zobrazí: The University Description field is required.</li><li>Není-li vyplněno pole University Name zobrazí: The University Neme field is Required.</li><li>Není-li vyplněno pole University Type zobrazí: The University Type field is required.</li><li>Není-li vyplněno pole University Email zobrazí: The email field must be a valid email address.</li><li>Není-li vyplněno pole University Phone zobrazí: The phone field format is invalid.</li><li>Není-li vyplněno pole University Website zobrazí: The website field must be a valid URL.</li><li>Není-li vyplněno pole University City zobrazí: The University City field is required.</li><li>Není-li vyplněno pole University Street and Number zobrazí: The University Street and Number field is required.</li><li>Není-li vyplněno pole University Zip Code zobrazí: The University Zip Code field is required.</li></ul></td></tr></tbody></table>

**Alternativní scénář AS3 – Chybný formát emailu**

| Krok | Role | Akce |
| --- | --- | --- |
| 5c1 | Aktér | Při úpravě atributů zadá špatný formát emailu a stiskne tlačítko “SAVE”. |
| 5c1 | Systém | Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.<br><br>Zobrazí chybovou hlášku: The email field must be a valid email address.<br><br>Zůstane na obrazovce “Administration – About University” a neprovede žádné změny.  <br>Kontroluje, že email má formát: {alespoň jeden znak}@{alespoň jeden znak}.{alespoň jeden znak} |

**Alternativní scénář AS4 – Chybný formát telefonu**

| Krok | Role | Akce |
| --- | --- | --- |
| 5d1 | Aktér | Vyplní všechna pole validními údaji a zadá chybný formát telefonu a stiskne tlačítko “SAVE”. |
| 5d2 | Systém | Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.<br><br>Zobrazí chybovou hlášku: The phone field format is invalid.<br><br>Zůstane na obrazovce “Administration – About University” a neprovede žádné změny.  <br>Kontroluje, že telefon obsahuje pouze čísla, má alespoň devět znaků a může obsahovat předčíslí. |

**Alternativní scénář AS5 – Chybný formát univerzitních stránek**

| Krok | Role | Akce |
| --- | --- | --- |
| 5e1 | Administrátor | Vyplní všechna pole validními údaji a zadá chybný formát odkazu na web vysoké školy a stiskne tlačítko “SAVE”. |
| --- | --- | --- |
| 5e2 | Systém | Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.<br><br>Zobrazí chybovou hlášku: The website field must be a valid URL.<br><br>Zůstane na obrazovce “Administration – About University” a neprovede žádné změny. |

**Alternativní scénář AS6 – Neuložení provedených změn**

| Krok | Role | Akce |
| --- | --- | --- |
| 5f1 | Aktér | Stiskne tlačítko “CANCEL”. |
| 5f2 | Systém | Zobrazí modální okno s potvrzením o opuštění zakladání školy.  <br>Zobrazí:  <br>Nadpis - Cancel editing university profile.<br><br>Text - Are you sure you want to cancel editing university profile? All your progress will be lost!<br><br>Tlačítka - CLOSE WINDOW, CONFIRL CANCEL, X |
| 5f3 | Aktér | Stiskne tlačítko “CONFIRM CANCEL” |
| 5f4 | Systém | Neuloží provedené změny a zobrazí stránku “Administration – Universities”. |

**Alternativní scénář AS7 – Částečné opuštění úpravy profilu vysoké školy**

| Krok | Role | Akce |
| --- | --- | --- |
| 5g1 | Aktér | Stiskne tlačítko “CANCEL”. |
| 5g2 | Systém | Zobrazí modální okno s potvrzením o opuštění zakladání školy.  <br>Zobrazí:  <br>Nadpis - Cancel editing university profile.<br><br>Text - Are you sure you want to cancel editing university profile? All your progress will be lost!<br><br>Tlačítka - CLOSE WINDOW, CONFIRL CANCEL, X |
| 5g3 | Aktér | Stiskne tlačítko “CLOSE WINDOW” nebo “X” |
| 5g4 | Systém | Neprovede žádné změny a zůstane na obrazovce “Administration – About University”. |