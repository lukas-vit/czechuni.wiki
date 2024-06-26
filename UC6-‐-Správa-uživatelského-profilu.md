**Název případu užití**

Správa uživatelského profilu

**Identifikace případu užití**

UC6

**Identifikace obrazovek, které se vztahují k případu užití**

Profile, Profile - Account Information, Profile – Password Update, Profile – Your Applications, Application Information – Previous Studies, Application Information – Adresses, Application Information – Personal Information, Find my Education, Profile - Settings

**Cíl případu užití**

Umožnit uživateli spravovat a editovat svůj profil, zejména údaje o něm a zobrazovat podané či rozpracované přihlášky v Sekci My Application.

**Primární aktér(ři)**

Registrovaný uživatel, Správce vysoké školy, Správce studijních programů, Administrátor

**Pomocný aktér(ři)**

**Vstupní podmínky**

Uživatel je přihlášen, nachází se na obrazovce Find my education.

**Výstupní podmínky**

Zobrazený uživatelský profil přihlášeného registrovaného uživatele a uložení editovaných údajů o uživateli. 

**Základní scénář 1 - Úprava profilu**

| Krok | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Klikne na ikonu uživatelského profilu (na své uživatelské jméno) v horní liště obrazovky a vybere tlačítko “Profile”. |
| 2   | Systém | Zobrazí obrazovku “Profile - Account Information”, kde jsou předvyplněná pole k editaci.  <br><br/>Zobrazená pole k editaci:  <br>First Name, Last Name, Phone, Email |
| 3   | Aktér | Edituje údaje, zadává validní údaje a klikne na tlačítko “SAVE”. |
| 4   | Systém | Ukládá zeditované údaje do databáze. Stále zobrazuje obrazovku “Profile - Account Information”. |

**Alternativní scénář AS1-1 - nevyplnění údajů při úpravě profilu**

<table><tbody><tr><th><p>Krok</p></th><th><p>Role</p></th><th><p>Akce</p></th></tr><tr><td><p>3a1</p></td><td><p>Aktér</p></td><td><p>Odstraní některý z předvyplněných údajů a nevyplní pole novým údajem.</p></td></tr><tr><td><p>3a2</p></td><td><p>Systém</p></td><td><p>Validuje vyplnění polí. Zobrazí chybovou hlášku:</p><ul><li>Chybí-li vyplněné First Name zobrazí: First Name is required.</li><li>Chybí-li vyplněné Last Name zobrazí: Last Name is required.</li><li>Chybí-li vyplněný Email zobrazí: Email is invalid.</li><li>Chybí-li vyplněný Phone zobrazí: Phone number is invalid.</li></ul><p>Neuloží provedené změny, zůstane na obrazovce “Profile - Account Information”.</p></td></tr></tbody></table>

**Alternativní scénář AS1-2 – duplikace emailů při úpravě profilu**

| Krok | Role | Akce |
| --- | --- | --- |
| 3b1 | Aktér | Edituje pole Email a zadá emailovou adresu, která je již obsazená |
| 3b2 | Systém | Validuje vyplnění polí. Zobrazí chybovou hlášku: The email has already been taken.<br><br>Neuloží provedené změny, zůstane na obrazovce “Profile - Account Information”. |

**Alternativní scénář AS1-3 – chybný formát telefonu při úpravě profilu**

| Krok | Role | Akce |
| --- | --- | --- |
| 2c1 | Aktér | Edituje pole Phone a zadá nevalidní formát telefonníáho čísla. |
| 2c2 | Systém | Validuje vyplnění polí. (U telefonu kontruloje že jsou zadané pouze čísla, že pole není prázdné a že řetězec čísel má alespoň 9 čísel, může obsaovat předčíslí).  <br>Zobrazí chybovou hlášku: Phone number is invalid.<br><br>Neuloží provedené změny, zůstane na obrazovce “Profile - Account Information”. |

**Základní scénář 2 - Správa přihlášek - zobrazení dokončených přihlášek - Registrovaný uživatel**

| Kroky | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Klikne na ikonu profilu v horní liště obrazovky a klikne na tlačítko “Profile”. |
| 2   | Systém | Zobrazí obrazovku “Profile - Account Information”. |
| 3   | Aktér | Klikne na záložku “Aplications” v levém menu. |
| 4   | Systém | Zobrazí obrazovku “Profile – Your Applications”, kde jsou rozpracované a dokončené přihlášky. |
| 5   | Aktér | Klikne na dokončenou přihlášku (Completed) na tlačítko “DETAIL”. |
| 6   | Systém | Zobrazuje Summary podané přihlášky ke studijnímu programu. |
| 7   | Aktér | Klikne na tlačítko “BACK”. |
| 8   | Systém | Zobrazí obrazovku “Profile – Your Applications”. |

**Základní scénář 3 - Změna hesla**

| Kroky | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Klikne na ikonu profilu v horní liště obrazovky a klikne na tlačítko “Profile”. |
| 2   | Systém | Zobrazí obrazovku “Profile - Account Information”. |
| 3   | Aktér | Klikne na záložku “Password” |
| 4   | Systém | Zobrazí obrazovku “Profile – Password Update”, kde jsou zobrazené pole k vyplnění.  <br><br/>Zobrazená pole:  <br>Current password, New Password, Confirm Password |
| 5   | Aktér | Vyplní pole Current password současným heslem a poté si zvolí nové heslo (heslo musí mít alespoň 8 znaků, malé veké znaky a speciální znaky a číslici), které vyplní do polí New password a Confirm password.<br><br>Klikne na tlačítko “SAVE”. |
| 6   | Systém | Změní údaje a uloží je do databáze. Zobrazí informativní hlášku o uloženi (Saved.) Stále zobrazuje obrazovku “Password”. |

**Alternativní scénář AS3-4 - Chybný formát nového hesla**

| Kroky | Role | Akce |
| --- | --- | --- |
| 5d1 | Aktér | Vyplní pole Current Password současným heslem a poté zadá nevalidní řetězec do pole New Password. |
| 5d2 | Systém | Ihned zvaliduje pole New Password a zobrazí chybovou hlášku: Password must contain at least 8 characters, including one uppercase letter, one lowercase letter, and one number.<br><br>Neuloží provedené změny, zůstane na obrazovce “Profile – Password Update”. |

**Alternativní scénář AS3-5 - Chybně zadané potvrzení nového hesla**

| Kroky | Role | Akce |
| --- | --- | --- |
| 4e1 | Aktér | Vyplní pole Current password současným heslem a poté si zvolí nové heslo (heslo musí mít alespoň 8 znaků, malé veké znaky a speciální znaky a číslici), které vyplní do pole New Password. |
| 4e2 | Aktér | Zadá do pole Confirm Password jiný řetězec než , který zadal do pole New Password. |
| 4e3 | Systém | Ihned zvaliduje pole Confirm Password a zobrazí chybovou hlášku: Passwords do not match.<br><br>Neuloží provedené změny, zůstane na obrazovce “Profile – Password Update” |

**Alternativní scénář AS3-6 - Chybně zadané původní heslo**

| Kroky | Role | Akce |
| --- | --- | --- |
| 4f1 | Aktér | Vyplní pole Current password jiným řetězcem, než je jeho současné heslo. |
| 4f2 | Aktér | Zvolí nové heslo (heslo musí mít alespoň 8 znaků, malé a veké znaky, speciální znaky a číslici), které vyplní do pole New Password a Confirm Password a stiskne tlačítko “SAVE”. |
| 4f3 | Systém | Zvaliduje vyplněná pole a zobrazí chybovou hlášku u pole Current Password: The password is incorrect.  <br>Nezmění heslo a neuloží žádné údaje. |

**Základní scénář 4 - Úprava informací do přihlášky - Registrovaný uživatel**

| Kroky | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Klikne na ikonu profilu v horní liště obrazovky a klikne na tlačítko “Profile”. |
| 2   | Systém | Zobrazí obrazovku “Profile - Account Information”. |
| 3   | Aktér | Klikne na záložku “Application Information – Personal Information”. |
| 4   | Systém | Zobrazí obrazovku “Application Information - Profile Information”, kde jsou předvyplněná pole k editaci.  <br>Zobrazí:  <br>Passport Number, Highest Education Level, Gender, Birth Date, Birth Place, Nationality |
| 5   | Aktér | Edituje potřebné údaje a stiskne tlačítko “SAVE”. |
| 6   | Systém | Změní údaje a uloží je do databáze. Zobrazí informativní hlášku o uloženi ("Personal Information upadted successfully.) Stále zobrazuje obrazovku “Application information – Personal Information”. |
| 7   | Aktér | Klikne na záložku “Application Information – Adresses”. |
| 8   | Systém | Zobrazí obrazovku “Application Information - Addresses” se sekcí Permanent Address, kde jsou předvyplněná pole k editaci.  <br>Zobrazí:  <br>Street , City, Zip Code, Country |
| 9   | Aktér | Stiskne check box “The contact address is different from the permanent address” |
| 10  | Systém | Zobrazí přídavnou sekci Contact Address, kde jsou kde jsou předvyplněná pole k editaci, týkající se kontaktní adresy.  <br>Zobrazí:  <br>Street, City, Zip Code, Country |
| 11  | Aktér | Edituje potřebné údaje a stiskne tlačítko “SAVE”. |
| 12  | Systém | Změní údaje a uloží je do databáze. Zobrazí informativní hlášku o uloženi (Saved.) Stále zobrazuje obrazovku “Application Information - Addresses”. |
| 13  | Aktér | Klikne na záložku “Application information – Previous Study”. |
| 14  | Systém | Zobrazí obrazovku “Application Information – Previous Studies”, kde jsou předvyplněná pole k editaci, podle předchozího studia.  <br><br/>Pro předchozí vzdělání vysoká škola zobrazí:  <br>University Name, University Country, Field of Study, Study Branch, Start Date, End Date<br><br>Pro předchozí vzdělání střední škola zobrazí:<br><br>School Name, School Country, End Date |
| 15  | Aktér | Edituje potřebné údaje a stiskne tlačítko “SAVE”. |
| 16  | Systém | Změní údaje a uloží je do databáze. Zobrazí informativní hlášku o uloženi (Saved.) Stále zobrazuje obrazovku “Application information – Last Study”. |

**Alternativní scénář AS4-7 - Nevyplnění polí u Application information – Personal Information - Registrovaný uživatel**

<table><tbody><tr><th><p>Kroky</p></th><th><p>Role</p></th><th><p>Akce</p></th></tr><tr><td><p>5g1</p></td><td><p>Aktér</p></td><td><p>Odstraní některá z předvyplněných polí u Birth Date, <a id="_Int_xIhKVwqF"></a>Birth Place, Passport Number.</p></td></tr><tr><td><p>5g2</p></td><td><p>Systém</p></td><td><p>Po odstranění informací z polí zobrazí chybovou hlášku:</p><ul><li>Pro Birth Date: Birth date is required.</li><li>Pro <a id="_Int_JbZCcGZp"></a>Birth Place: Birth place is required.</li><li>Pro Passport Number: Passport number is required.</li></ul><p>Formulář nejde bez nevyplněných polí uložit.</p></td></tr></tbody></table>

**Alternativní scénář AS4-8 - Nevyplnění polí u Application information – Addresses - Registrovaný uživatel**

<table><tbody><tr><th><p>Kroky</p></th><th><p>Role</p></th><th><p>Akce</p></th></tr><tr><td><p>11h1</p></td><td><p>Aktér</p></td><td><p>Odstraní v sekci Permanent Address něterá z polí Street, City nebo ZIP Code nebo odstraní v sekci Contact Address něterá z polí Street, City neboZIP Code.</p></td></tr><tr><td><p>11h2</p></td><td><p>Systém</p></td><td><p>Po odstranění informací z polí zobrazí chybovou hlášku:</p><ul><li>Pro Street: Street is required.</li><li>Pro City: City is required.</li><li>Pro ZIP Code: Zip is required and must be valid.</li></ul><p>Formulář nejde bez nevyplněných polí uložit.</p></td></tr></tbody></table>

**Alternativní scénář AS4-9 - Nevyplnění polí u Application information – Previous Study - Registrovaný uživatel**

<table><tbody><tr><th><p>Kroky</p></th><th><p>Role</p></th><th><p>Akce</p></th></tr><tr><td><p>15i1</p></td><td><p>Aktér</p></td><td><p>Edituje potřebné údaje a nevyplní některá pole.</p></td></tr><tr><td><p>15i2</p></td><td><p>Systém</p></td><td><p>Po odstranění informací z polí zobrazí chybovou hlášku:</p><ul><li>Není-li vyplněno University Name zobrazí: University Name is required.</li><li>Není-li vyplněno University Name zobrazí: Field of study is required.</li><li>Není-li vyplněno University Name zobrazí: Specialization is required.</li><li>Není-li vyplněno University Name zobrazí: Start date must be in DD-MM-YYYY format.</li><li>Není-li vyplněno University Name zobrazí: End date must be in DD-MM-YYYY format.</li><li>Není-li vyplněno School Name zobrazí: School Name is required.</li><li>Není-li vyplněno School Country zobrazí: School Country is required.</li></ul></td></tr></tbody></table>

**Alternativní scénář AS4-10 - Chybný formát u ZIP Code u Application information – Addresses - Registrovaný uživatel**

| Kroky | Role | Akce |
| --- | --- | --- |
| 10j1 | Aktér | Edituje pole ZIP Code (Buď u trvalé nebo kontaktní adresy) a zadá nesprávný řetězec. |
| 10j2 | Systém | Validuje údaj vyplněný do pole ZIP Code (Pole musí obsahovat alespoň dva znaky, může obsahovat písmena, čísla a mezery a může být dlouhé maximálně na deset znaků)  <br><br>Zobrazí chybovou hlášku: Zip is required and must be valid.<br><br>Formulář nejde s chybným řetězcem v poli uložit. |

**Základní scénář 5 - Odstranění uživatelského profilu - Registrovaný uživatel**

| Krok | Role | Akce |
| --- | --- | --- |
| 1 | Aktér | Klikne na ikonu profilu v horní liště obrazovky a klikne na tlačítko “Profile”. |
| 2 | Systém | Zobrazí obrazovku “Profile - Account Information”. |
| 3 | Aktér| Klikne na tlačítko "Settings" v levém menu. |
| 4 | Systém | Zobrazí obrazovku “Profile - Settings”. |
| 5 | Aktér| Klikne na tlačítko "DELETE PROFILE". |
| 6 | Systém | Zobrazí modální okno s potvrzením o odstranění.  <br>Zobrazí:  <br>Nadpis - Delete Profile<br><br>Text - Are you sure you want to delete this profile?<br><br>Tlačítka - CLOSE WINDOW, DELETE, X |
| 7 | Aktér | Stiskne tlačítko “DELETE”. |
| 8 | Systém | Odstraní profil uživatele, vymaže ho z databáze. Zobrazí obrazovku “Find my Education”. Zobrazí informativní hlášku o úspěšném provedení operace: Your account has been deleted. |

**Alternativní scénář AS5-11 - Nedstranění uživatelského profilu - Registrovaný uživatel**

| Krok | Role | Akce |
| --- | --- | --- |
| 7k1 | Aktér | Stiskne tlačítko “CLOSE WINDOW” nebo "X". |
| 7k2 | Systém | Neprovede žádné změny. Zavře modální okno a zůstane na obrazovce "Profile - Settings". |


**Základní scénář 6 - Správa adresy - Správce vysoké školy, Správce studijních programů, Administrátor**

| Krok | Role | Akce |
| --- | --- | --- |
| 1 | Aktér | Klikne na ikonu profilu v horní liště obrazovky a klikne na tlačítko “Profile”. |
| 2 | Systém | Zobrazí obrazovku “Profile - Account Information”. |
| 3 | Aktér| Klikne na tlačítko "Address" v levém menu. |
| 4 | Systém | Zobrazí obrazovku “Application Information – Addresses” se sekcí Permanent Address, kde jsou předvyplněná pole k editaci.  <br>Zobrazí:  <br>Street , City, Zip Code, Country |
| 5 | Aktér | Stiskne check box “The contact address is different from the permanent address” |
| 6 | Systém | Zobrazí přídavnou sekci Contact Address, kde jsou kde jsou předvyplněná pole k editaci, týkající se kontaktní adresy.  <br>Zobrazí:  <br>Street, City, Zip Code, Country |
| 7 | Aktér | Edituje potřebné údaje a stiskne tlačítko “SAVE”. |
| 8 | Systém | Změní údaje a uloží je do databáze. Zobrazí informativní hlášku o uloženi (Saved.) Stále zobrazuje obrazovku “Application Information - Addresses”. | .|

**Alternativní scénář AS6-12 - Nevyplnění polí u Application information – Addresses - Správce vysoké školy, Správce studijních programů, Administrátor**

<table><tbody><tr><th><p>Kroky</p></th><th><p>Role</p></th><th><p>Akce</p></th></tr><tr><td><p>7l1</p></td><td><p>Aktér</p></td><td><p>Odstraní v sekci Permanent Address něterá z polí Street, City nebo ZIP Code nebo odstraní v sekci Contact Address něterá z polí Street, City neboZIP Code.</p></td></tr><tr><td><p>7l2</p></td><td><p>Systém</p></td><td><p>Po odstranění informací z polí zobrazí chybovou hlášku:</p><ul><li>Pro Street: Street is required.</li><li>Pro City: City is required.</li><li>Pro ZIP Code: Zip is required and must be valid.</li></ul><p>Formulář nejde bez nevyplněných polí uložit.</p></td></tr></tbody></table>
