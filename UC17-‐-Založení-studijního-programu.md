**Název případu užití**

Založení studijního programu

**Identifikace případu užití**

UC17

**Identifikace obrazovek, které se vztahují k případu užití**

Administration, Administration – Programme Information, Administration - Study Programmes

**Cíl případu užití**

Umožnit aktérům založit nový studijní program.  

**Primární aktér(ři)**

Administrátor, Správce studijních programů, Správce vysoké školy

**Pomocný aktér(ři)**

**Vstupní podmínky**

Aktér se nachází kdekoliv v administrátorské sekci Administration.

**Výstupní podmínky**

Založený nový studijní program.

**Základní scénář**
| Krok | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Klikne na tlačítko “Programmes”. |
| 2   | Systém | Zobrazí obrazovku “Administration - Study Programmes”, kde je seznam studijních programů, které má daný uživatel na starost. |
| 3   | Aktér | Klikne na tlačítko “NEW”. |
| 4   | Systém | Zobrazí obrazovku “Administration – Programme Information”, kde jsou všechny atributy studijního programu, které se musí nastavit.<br><br>Povinné tributy:  <br>Programme name, Programme Length, Application Deadline, Start Date, End Date, Price, Location, Specialization, Form of Study, University, Degree type, Languages, Required Attachments, Short Description, Long Description, Subjects, Requirements, Header Image, Logo Image |
| 5   | Aktér | Vyplní správně potřebné atributy a stiskne tlačítko “SAVE”. |
| 6   | Systém | Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.<br><br>Uloží a založí profil vysoké školy.  <br>Zobrazí obrazovku “Administration - Study Programmes”.<br><br>Zobrazí informační hlášku o úspěšném provedení operace: Programme stored successfully. |

**Alternativní scénář AS1 – Zobrazení náhledu před uložením**

| Krok | Role | Akce |
| --- | --- | --- |
| 5a1 | Aktér | Vyplní potřebné atributy a stiskne tlačítko “PREVIEW”. |
| 5a2 | Systém | Zobrazí v novém okně náhled toho, jak bude vypadat stránka “Programme” pro studijní program. |

**Alternativní scénář AS2 – Nevyplnění povinných údajů**

<table><tbody><tr><th><p>Krok</p></th><th><p>Role</p></th><th><p>Akce</p></th></tr><tr><td><p>5b1</p></td><td><p>Aktér</p></td><td><p>Nechá některý atribut nevyplněný a stiskne tlačítko “SAVE”.</p></td></tr><tr><td><p>5b2</p></td><td><p>Systém</p></td><td><p>Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.<br>Neprovede žádné změny a zůstane na stejné obrazovce.</p><p>Zobrazí chybovou hlášku.</p><ul><li>Není-li vyplněno pole Programme Name zobrazí: The Programme Name field is required.</li><li>Není-li vyplněno pole Programme Length zobrazí: The Programme Length field is required.</li><li>Není-li vyplněno pole Application Deadline zobrazí: The Application Deadline field is required.</li><li>Není-li vyplněno pole Start Date zobrazí: The Start Date field is required.</li><li>Není-li vyplněno pole End Date zobrazí: The End Date field is required.</li><li>Není-li vyplněno pole Price zobrazí: The Price field is required.</li><li>Není-li vyplněno pole Location zobrazí: The Location field is required.</li><li>Není-li vyplněno pole Specialization zobrazí: The Specialization field is required.</li><li>Není-li vyplněno pole Form of Study zobrazí: The Form of Study field is required.</li><li>Není-li vyplněno pole University zobrazí: The Unversity field is required.</li><li>Není-li vyplněno pole Degree Type zobrazí: The Degree Type field is required.</li><li>Není-li vyplněno pole Languages zobrazí: The Languages field is required.</li><li>Není-li vyplněno pole Required Attachments zobrazí: The Required Attachments field is required.</li><li>Není-li vyplněno pole Short Description zobrazí: The Short Description field is required.</li><li>Není-li vyplněno pole Long Description zobrazí: The Long Description field is required.</li><li>Není-li vyplněno pole Subjects zobrazí: The Subjects field is required.</li><li>Není-li vyplněno pole Requirements zobrazí: The Requirements field is required.</li><li>Není-li vyplněno pole Header Image zobrazí: The Header Image field is required.</li><li>Není-li vyplněno pole Logo Image: The Logo Image field is required.</li></ul></td></tr></tbody></table>

**Alternativní scénář AS3 – Nezaložení studijního programu**

| Krok | Role | Akce |
| --- | --- | --- |
| 5c1 | Aktér | Stiskne tlačítko “CANCEL”. |
| 5c2 | Systém | Zobrazí modální okno s potvrzením o opuštění zakladání studijního programu.  <br>Zobrazí:  <br>Nadpis - Cancel creating programme<br><br>Text - Are you sure you want to cancel creating programme? All your progress will be lost!<br><br>Tlačítka - CLOSE WINDOW, CONFIRL CANCEL, X |
| 5c3 | Aktér | Stiskne tlačítko “CONFIRM CANCEL”. |
| 5c4 | Systém | Neuloží provedené změny a zobrazí stránku “Administration - Study Programmes”. |

**Alternativní scénář AS4 – Částečné opuštění zakládání studijního programu**

| Krok | Role | Akce |
| --- | --- | --- |
| 5d1 | Aktér | Stiskne tlačítko “CANCEL”. |
| 5d2 | Systém | Zobrazí modální okno s potvrzením o opuštění zakladání studijního programu.  <br>Zobrazí:  <br>Nadpis - Cancel creating programme<br><br>Text - Are you sure you want to cancel creating programme? All your progress will be lost!<br><br>Tlačítka - CLOSE WINDOW, CONFIRL CANCEL, X |
| 5d3 | Aktér | Stiskne tlačítko “CLOSE WINDOW” nebo “X”. |
| 5d4 | Systém | Neprovede žádné změny a zůstane na obrazovce “Administration – Programme Information”. |

**Alternativní scénář AS5 – Chybný formát délky programu**

| Krok | Role | Akce |
| --- | --- | --- |
| 5e1 | Aktér | Vyplní všechny pole validními údaji, ale do pole Programme Length zadá chybný formát. Stiskne tlačítko “SAVE”. |
| 5c2 | Systém | Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.  <br>Zobrazí chybovou hlášku:  <br>Zadal-li příliš dlouhé číslo zobrazí: The length field must not be greater than 100.<br><br>Zadal-li chybný formát zobrazí: The length field must be a number.<br><br>Neprovede žádné změny a zůstane na obrazovce “Administration – Programme Information”.  <br>U délky studia kontroluje to, že pole nesmí být prázdné a může obsahovat pouze čísla menší než 100 a pro desetinnou čárku je použita tečka. |

**Alternativní scénář AS6 – Chybný formát ceny programu**

| Krok | Role | Akce |
| --- | --- | --- |
| 5f1 | Aktér | Vyplní všechny pole validními údaji, ale do pole Price zadá chybný formát. Stiskne tlačítko “SAVE”. |
| 5f2 | Systém | Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.  <br>Zobrazí chybovou hlášku:  <br>Zadal-li příliš dlouhé číslo zobrazí: The price field must not be greater than 1000000.<br><br>Zadal-li chybný formát zobrazí: The price field must be a number.<br><br>Neprovede žádné změny a zůstane na obrazovce “Administration – Programme Information”.  <br>U ceny studia kontroluje to, že pole nesmí být prázdné a může obsahovat pouze čísla menší než 1000000 a pro desetinnou čárku je použita tečka. |

**Alternativní scénář AS7 – Překročení maximální délky krátkého popisu programu**

| Krok | Role | Akce |
| --- | --- | --- |
| 5g1 | Aktér | Vyplní všechny pole validními údaji, ale v poli Short Description zadá příliš mnoho znaků. |
| 5g2 | Systém | Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.  <br>Zobrazí chybovou hlášku:  <br>Neprovede žádné změny a zůstane na obrazovce “Administration – Programme Information”.  <br>U krátkého popisu studijního programu kontroluje, že počet znaků není větší než 255. |

**Alternativní scénář AS8 – Klonováví studijního programu**

| Krok | Role | Akce |
| --- | --- | --- |
| 3h1 | Aktér | Klikne na tlačítko “CLONE” u studijního programu, který chce naklonovat. |
| 3h2 | Systém | Zobrazí obrazovku “Administration – Programme Information”, kde jsou všechny atributy studijního programu, které se musí nastavit. Všechny atributy kromě Header Image a Logo Image jsou předvyplněné podle studijního programu, který je klonován. |
