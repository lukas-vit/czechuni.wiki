
|**Název případu užití**|Správa profilu vysoké školy|
| :- | :- |
|**Identifikace případu užití** |UC15|
|**Identifikace obrazovek, které se vztahují k případu užití** |<p>Administration, Universities, About University</p><p></p>|
|**Cíl případu užití**|Umožnit administrátorovi, správci studijních programů nebo správci univerzity spravovat profil vysoké školy a upravovat o ní údaje. |
|**Primární aktér(ři)**|Administrátor, správce studijních programů, správce vysoké školy|
|**Pomocný aktér(ři)**||
|**Vstupní podmínky**|Aktér se nachází kdekoliv v administrátorské sekci Administration.|
|**Výstupní podmínky**|Upravený profil vysoké školy.|
|**Základní scénář - Administrátor a správce studijních programů**||

|Krok|Role|Akce|
| :- | :- | :- |
|1|Aktér|Klikne na tlačítko “Universities” v levém menu.|
|2|Systém|Zobrazí obrazovku “Universities”, kde je seznam vysokých škol.|
|3|Aktér|Klikne na tlačítko “EDIT” u vysoké školu, jejíž profil chce upravit.|
|4|Systém|<p>Zobrazí stránku “About University”, kde jsou v první záložce všechny atributy vysoké školy, které může uživatel upravit a v druhé záložce jsou přiřazené studijní programy.<br><br>Atributy Povinné:</p><p>About University, University Name, University Type, University Email, University Phone, University Website, University City, University Street and Number, University Zip Code,  <br>Atributy nepovinné:<br>University Location Map, Number of University Programmes, Number of Students each Year, Date of University Foundation, Facebook link, Instagram link, X (Twitter) link, Youtube link, LinkedIn link, Header Image, Logo image Instagram link, X (Twitter) link, Youtube link, LinkedIn link, Logo image.</p>|
|5|Aktér|Upraví potřebné atributy a stiskne tlačítko “SAVE”.|
|6|Systém|<p>Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát. </p><p>Uloží a upraví profil vysoké školy. <br>Zobrazí obrazovku “Universities”</p><p>Zobrazí informační hlášku o úspěšném provedení operace: University updated successfully.</p>|

|||
| :- | :- |
|**Základní scénář - Správce vysoké školy**||

|Krok|Role|Akce|
| :- | :- | :- |
|1|Aktér|Klikne na tlačítko “University Profile” v levém menu.|
|2|Systém|<p>Zobrazí stránku “About University”, kde jsou v první záložce všechny atributy vysoké školy, které může uživatel upravit.<br><br>Atributy Povinné:</p><p>About University, University Name, University Type, University Email, University Phone, University Website, University City, University Street and Number, University Zip Code,  <br>Atributy nepovinné:<br>University Location Map, Number of University Programmes, Number of Students each Year, Date of University Foundation, Facebook link, Instagram link, X (Twitter) link, Youtube link, LinkedIn link, Header Image, Logo image Instagram link, X (Twitter) link, Youtube link, LinkedIn link, Logo image.</p>|
|5|Aktér|Upraví potřebné atributy a stiskne tlačítko “SAVE”.|
|6|Systém|<p>Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát. </p><p>Uloží a upraví profil vysoké školy. <br>Zobrazí obrazovku “Universities”</p><p>Zobrazí informační hlášku o úspěšném provedení operace: University updated successfully.</p>|

|||
| :- | :- |
|**Alternativní scénář AS1 – Zobrazení náhledu před uložením**||

|Krok|Role|Akce|
| :- | :- | :- |
|5a1|<p>Aktér</p><p></p>|Vyplní potřebné atributy a stiskne tlačítko “PREVIEW”.|
|5a2|Systém|Zobrazí v novém okně náhled toho, jak bude vypadat stránka “University Profile” pro upravený profil.|

|||
| :- | :- |
|**Alternativní scénář AS2 – Nevyplnění všech povinných údajů**||

|Krok|Role|Akce|
| :- | :- | :- |
|5b1|<p>Aktér</p><p></p>|Nechá některý z povinných atributů nevyplněný a stiskne tlačítko “SAVE”.|
|5b2|Systém|<p>Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát. <br>Neprovede žádné změny a zůstane na stejné obrazovce</p><p>Zobrazí chybovou hlášku.</p><p>- Není-li vyplněno pole University Description zobrazí: The University Description field is required.</p><p>- Není-li vyplněno pole University Name zobrazí: The University Neme field is Required.</p><p>- Není-li vyplněno pole University Type zobrazí: The University Type field is required.</p><p>- Není-li vyplněno pole University Email zobrazí: The email field must be a valid email address.</p><p>- Není-li vyplněno pole University Phone zobrazí: The phone field format is invalid.</p><p>- Není-li vyplněno pole University Website zobrazí: The website field must be a valid URL.</p><p>- Není-li vyplněno pole University City zobrazí: The University City field is required.</p><p>- Není-li vyplněno pole University Street and Number zobrazí: The University Street and Number field is required.</p><p>- Není-li vyplněno pole University Zip Code zobrazí: The University Zip Code field is required.</p>|

|||
| :- | :- |
|<p>**Alternativní scénář AS3 – Chybný formát emailu**</p><p></p>||

|Krok|Role|Akce|
| :- | :- | :- |
|5c1|<p>Aktér</p><p></p>|Při úpravě atributů zadá špatný formát emailu a stiskne tlačítko “SAVE”.|
|5c1|Systém|<p>Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.</p><p>Zobrazí chybovou hlášku: The email field must be a valid email address. </p><p>Zůstane na obrazovce “University Profile Detail” a neprovede žádné změny.<br>Kontroluje, že email má formát: {alespoň jeden znak}@{alespoň jeden znak}.{alespoň jeden znak}</p>|

|||
| :- | :- |
|**Alternativní scénář AS4 – Chybný formát telefonu** ||

|Krok|Role|Akce|
| :- | :- | :- |
|5d1|<p>Administrátor</p><p></p>|Vyplní všechna pole validními údaji a zadá chybný formát telefonu a stiskne tlačítko “SAVE”.|
|5d2|Systém|<p>Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.</p><p>Zobrazí chybovou hlášku: The phone field format is invalid. </p><p>Zůstane na obrazovce “University Profile Detail” a neprovede žádné změny.<br>Kontroluje, že telefon obsahuje pouze čísla, má alespoň devět znaků a může obsahovat předčíslí.</p>|

|||
| :- | :- |
|**Alternativní scénář AS5 – Chybný formát univerzitních stránek**||

|Krok|Role|Akce|
| :- | :- | :- |
|5e1|<p>Administrátor</p><p></p>|Vyplní všechna pole validními údaji a zadá chybný formát odkazu na web vysoké školy a stiskne tlačítko “SAVE”.|
|5e2|Systém|<p>Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.</p><p>Zobrazí chybovou hlášku: The website field must be a valid URL. </p><p>Zůstane na obrazovce “About University” a neprovede žádné změny.</p>|

|||
| :- | :- |
|**Alternativní scénář AS6 – Neuložení provedených změn**||

|Krok|Role|Akce|
| :- | :- | :- |
|5f1|Aktér|Stiskne tlačítko “CANCEL”.|
|5f2|Systém|<p>Zobrazí modální okno s potvrzením o opuštění zakladání školy.  <br>Zobrazí:  <br>Nadpis - Cancel editing university profile.</p><p>Text - Are you sure you want to cancel editing university profile? All your progress will be lost!</p><p>Tlačítka - CLOSE WINDOW, CONFIRL CANCEL, X</p>|
|5f3|Aktér|Stiskne tlačítko “CONFIRM CANCEL”|
|5f4|Systém|Neuloží provedené změny a zobrazí stránku “Universities”. |

|||
| :- | :- |
|<p>**Alternativní scénář AS7 – Částečné opuštění úpravy profilu vysoké školy**</p><p></p>||

|Krok|Role|Akce|
| :- | :- | :- |
|5g1|Aktér|Stiskne tlačítko “CANCEL”.|
|5g2|Systém|<p>Zobrazí modální okno s potvrzením o opuštění zakladání školy.  <br>Zobrazí:  <br>Nadpis - Cancel editing university profile.</p><p>Text - Are you sure you want to cancel editing university profile? All your progress will be lost!</p><p>Tlačítka - CLOSE WINDOW, CONFIRL CANCEL, X</p>|
|5g3|Aktér|Stiskne tlačítko “CLOSE WINDOW” nebo “X”|
|5g4|Systém|Neprovede žádné změny a zůstane na obrazovce “About University”.|

|||
| :- | :- |

