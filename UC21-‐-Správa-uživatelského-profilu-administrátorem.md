**Název případu užití**

Správa uživatelského profilu administrátorem

**Identifikace případu užití**

UC21

**Identifikace obrazovek, které se vztahují k případu užití**

Administration, Administration – Clients, Administration – Client Information

**Cíl případu užití**

Umožnit administrátorovi spravovat uživatelský profil.

**Primární aktér(ři)**

Administrátor

**Pomocný aktér(ři)**

**Vstupní podmínky**

Aktér se nachází kdekoliv v administrátorské sekci Administration.  

**Výstupní podmínky**

Upravený uživatelský profil.

**Základní scénář**

| Krok | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Klikne na tlačítko "Clients” v levém menu. |
| 2   | Systém | Zobrazí obrazovku “Administration – Clients”, kde je seznam všech uživatelů typu “registrovaný uživatel”. |
| 3   | Aktér | Klikne na tlačítko “EDIT” u profilu, který chce upravit. |
| 4   | Systém | Zobrazí obrazovku “Administration – Client Information”, kde jsou záložky Personal Information, Previous Study, Questions, Applications.  <br><br/>Atributy k editaci:  <br>First Name, Last Name, Gender, Phone, Passport, Birth Date, Birth Place, Email, Gdpr, Permanent Address, Contact Address, Role Id, Highest Educational Level Id, Auth Token, Email Verification Date, Nationality Id, University Id |
| 5   | Aktér | Upraví potřebné údaje a stiskne tlačítko “SAVE”. |
| 6   | Systém | Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.<br><br>Uloží upravený profil.<br><br>Zobrazí obrazovku “Administration – Clients”.  <br>Zobrazí hlášku o úspěšném provedení operace: Client updated successfully |

**Alternativní scénář AS1 – Nevyplnění všech údajů**

<table><tbody><tr><th><p>Krok</p></th><th><p>Role</p></th><th><p>Akce</p></th></tr><tr><td><p>5a1</p></td><td><p>Aktér</p></td><td><p>Nevyplní všechny údaje a stiskne tlačítko “SAVE”.</p></td></tr><tr><td><p>5a2</p></td><td><p>Systém</p></td><td><p>Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.</p><p>Zobrazí chybovou hlášku:</p><ul><li>Není-li vyplněno pole First Name zobrazí: The first name field is required.</li><li>Není-li vyplněno pole Last Name zobrazí: The last name field is required.</li><li>Není-li vyplněno pole Gender zobrazí: The gender field is required.</li><li>Není-li vyplněno pole Phone zobrazí: The phone field is required.</li><li>Není-li vyplněné pole Birth Date zobrazí: The birth date field must be a valid date.</li><li>Není-li vyplněné pole Birth Place zobrazí: The birth place field must be a string.</li><li>Není-li vyplněné pole Email zobrazí: The email field is required.</li></ul><p>Neprovede žádné změny a zůstane na obrazovce “Administration – Client Information”.</p><p>U ostatních polí se vrátí zpátky hodnota, kterou aktér při úpravě odstranil.</p></td></tr></tbody></table>

**Alternativní scénář AS2 – Opuštění správy profilu**

| Krok | Role | Akce |
| --- | --- | --- |
| 5b1 | Aktér | Klikne na jakékoliv tlačítko kromě “SAVE”. |
| 5b2 | Systém | Zobrazí modální okno s potvrzením o opuštění úpravy profilu.  <br>Zobrazí:  <br>Nadpis - Leave editing?<br><br>Text - Are you sure you want to leave this page? All your progress will be lost!<br><br>Tlačítka - CLOSE WINDOW, LEAVE PAGE, X |
| 5b3 | Aktér | Stiskne tlačítko “LEAVE PAGE”. |
| 5b4 | Systém | Neuloží provedené změny a zobrazí stránku “Administration – Clients”. |

**Alternativní scénář AS3 – Částečné opuštění správy profilu**

| Krok | Role | Akce |
| --- | --- | --- |
| 5c1 | Aktér | Klikne na jakékoliv tlačítko kromě “SAVE”. |
| 5c2 | Systém | Zobrazí modální okno s potvrzením o opuštění úpravy profilu.  <br>Zobrazí:  <br>Nadpis - Leave editing?<br><br>Text - Are you sure you want to leave this page? All your progress will be lost!<br><br>Tlačítka - CLOSE WINDOW, LEAVE PAGE, X |
| 5c3 | Aktér | Stiskne tlačítko “CLOSE WINDOW” nebo “X” |
| 5c4 | Systém | Neprovede žádné změny, zůstane na obrazovce “Administration – Client Information”. |

**Alternativní scénář AS4 – Chybný formát emailu**

| Krok | Role | Akce |
| --- | --- | --- |
| 5d1 | Aktér | Upraví potřebné údaje a do pole email zadá chybný formát a stiskne tlačítko “SAVE”. |
| 5d2 | Systém | Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.<br><br>Zobrazí chybovou hlášku: The email field must be a valid email address. Zůstane na obrazovce “Administration – Client Information”.<br><br>Neprovede žádné změny.  <br>Kontroluje, že email má formát: {alespoň jeden znak}@{alespoň jeden znak}.{alespoň jeden znak} |

**Alternativní scénář AS5 – Chybný formát telefonu**

| Krok | Role | Akce |
| --- | --- | --- |
| 5e1 | Aktér | Vyplní všechna pole validními údaji a zadá chybný formát telefonu a stiskne tlačítko “SAVE” |
| 5e2 | Systém | Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.<br><br>Zobrazí chybovou hlášku: The phone field format is invalid.<br><br>Zůstane na obrazovce “Administration – Client Information” a neprovede žádné změny.  <br>Kontroluje, že telefon obsahuje pouze čísla, má alespoň devět znaků a může obsahovat předčíslí. |