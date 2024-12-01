**Název případu užití**

Přiřazení role a správa profilu správce vysoké školy a správce studijních programů

**Identifikace případu užití**

UC20

**Identifikace obrazovek, které se vztahují k případu užití**

Administration, Administration – Users, Administration – User Information, Administration – Clients, Administration – Client Information

**Cíl případu užití**

Umožnit administrátorovi založit a spravovat profil správce vysoké školy nebo správce studijních programů.

**Primární aktér(ři)**

Administrátor

**Pomocný aktér(ři)**

**Vstupní podmínky**

Aktér se nachází kdekoliv v administrátorské sekci Administration. 

**Výstupní podmínky**

Založený a upravený profil správce vysoké školy nebo správce studijních programů.

**Základní scénář – Založení profilu správce**

| Krok | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Klikne na tlačítko "Clients” v levém menu. |
| 2   | Systém | Zobrazí obrazovku “Administration – Clients”, kde je seznam všech uživatelů typu “registrovaný uživatel”. |
| 3   | Aktér | Klikne na tlačítko “EDIT” u profilu, který chce změni na administrátorský. |
| 4   | Systém | Zobrazí obrazovku “Administration – Client Information”, kde jsou předvyplněná pole (podle toho, co vše uživatel vyplnil).  <br><br/>Zobrazí záložky: Personal Information, Previous Study, Questions, Applications. Zobrazí uživateli záložku Personal Information. |
| 5   | Aktér | Upraví hodnotu v poli Role Id podle potřeby.  <br><br/>Přehled kódů:<br><br>1 - registrovaný uživatel<br><br>2 - administrátor<br><br>3 - správce vysoké školy<br><br>4 - správce studijních programů |
| 6   | Systém | Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.<br><br>Uloží změny a změní roli upravovaného uživatele.  <br>Zobrazí obrazovku “Administration – Users”.  <br>Zobrazí hlášku o úspěšném provedení operace: Client updated successfully |

**Základní scénář 2 - Správa profilu správce**

| Krok | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Klikne na tlačítko "Users” v levém menu. |
| 2   | Systém | Zobrazí obrazovku “Administration – Users”, kde je seznam všech uživatelů typu “správce vysoké školy”, “administrátor” a “správce studijních programů”. |
| 3   | Aktér | Klikne na tlačítko “EDIT” u profilu, který chce upravit. |
| 4   | Systém | Zobrazí obrazovku “Administration – User Information”, kde jsou povinná pole k vyplnění.  <br><br/>Povinné atributy k vyplnění:  <br>Last Neme, First Name, Email, Phone, Role,<br><br>Nepovinné atributy:<br><br>University |
| 5   | Aktér | Upraví potřebné údaje správnými hodnotami a stiskne tlačítko “SAVE”. |
| 6   | Systém | Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.<br><br>Uloží upravený profil. Zobrazí obrazovku “Administration – Users”  <br>Zobrazí hlášku o úspěšném provedení operce: User updated successfully |

**Alternativní scénář AS2-1 – Nevyplnění všech údajů**

<table><tbody><tr><th><p>Krok</p></th><th><p>Role</p></th><th><p>Akce</p></th></tr><tr><td><p>5a1</p></td><td><p>Aktér</p></td><td><p>Nevyplní všechny údaje a stiskne tlačítko “SAVE”.</p></td></tr><tr><td><p>5a2</p></td><td><p>Systém</p></td><td><p>Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.</p><p>Zobrazí chybovou hlášku:</p><ul><li>Není-li vyplněno pole Last Name zobrazí: The last name field is required.</li><li>Není-li vyplněné pole First Name zobrazí: The first name field is required.</li><li>Není-li vyplněné pole Email zobrazí: The email field is required.</li><li>Není-li vyplněné pole Phone zobrazí: The phone field is required.</li></ul><p>Neprovede žádné změny a zůstane na obrazovce "Administration – User Information”.</p></td></tr></tbody></table>

**Alternativní scénář AS2-2 – Opuštění správy profilu**

| Krok | Role | Akce |
| --- | --- | --- |
| 5b1 | Aktér | Klikne na jakékoliv tlačítko kromě “SAVE”. |
| 5b2 | Systém | Zobrazí modální okno s potvrzením o opuštění úpravy profilu.  <br>Zobrazí:  <br>Nadpis - Leave editing?<br><br>Text - Are you sure you want to leave this page? All your progress will be lost!<br><br>Tlačítka - CLOSE WINDOW, LEAVE PAGE, X |
| 5b3 | Aktér | Stiskne tlačítko “LEAVE PAGE”. |
| 5b4 | Systém | Neuloží provedené změny a zobrazí stránku podle zvoleného tlačítka. |

**Alternativní scénář AS2-3 – Částečné opuštění správy profilu**

| Krok | Role | Akce |
| --- | --- | --- |
| 5c1 | Aktér | Klikne na jakékoliv tlačítko kromě “SAVE”. |
| 5c2 | Systém | Zobrazí modální okno s potvrzením o opuštění úpravy profilu.  <br>Zobrazí:  <br>Nadpis - Leave editing?<br><br>Text - Are you sure you want to leave this page? All your progress will be lost!<br><br>Tlačítka - CLOSE WINDOW, LEAVE PAGE, X |
| 5c3 | Aktér | Stiskne tlačítko “CLOSE WINDOW” nebo “X”. |
| 5c4 | Systém | Neprovede žádné změny zůstane na obrazovce “Administration – User Information”. |

**Alternativní scénář AS2-4 - Chybný formát emailu**

| Krok | Role | Akce |
| --- | --- | --- |
| 5d1 | Aktér | Upraví potřebné údaje a do pole email zadá chybný formát a stiskne tlačítko “SAVE”. |
| 5d2 | Systém | Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.<br><br>Zobrazí chybovou hlášku: The email field must be a valid email address.<br><br>Neprovede žádné změny.  <br>Kontroluje, že email má formát: {alespoň jeden znak}@{alespoň jeden znak}.{alespoň jeden znak} |

**Alternativní scénář AS2-5 – Chybný formát telefonu**

| Krok | Role | Akce |
| --- | --- | --- |
| 5e1 | Aktér | Vyplní všechna pole validními údaji a zadá chybný formát telefonu a stiskne tlačítko “SAVE”. |
| 5e2 | Systém | Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.<br><br>Zobrazí chybovou hlášku: The phone field format is invalid.<br><br>Zůstane na obrazovce “Administration – User Information” a neprovede žádné změny.  <br>Kontroluje, že telefon obsahuje pouze čísla, má alespoň devět znaků a může obsahovat předčíslí. |