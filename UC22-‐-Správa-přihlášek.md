**Název případu užití**

Správa přihlášek

**Identifikace případu užití**

UC22

**Identifikace obrazovek, které se vztahují k případu užití**

Administration, Administration – Application – Person Information, Administration – Application – Adresses, Administration – Application – Previous Study, Administration – Application – Services, Administration – Application – Attachments, Administration – Applications, Administration – Application - Application Info

**Cíl případu užití**

Umožnit administrátorovi spravovat rozpracované a dokončené přihlášky.

**Primární aktér(ři)**

Administrátor

**Pomocný aktér(ři)**

**Vstupní podmínky**

Aktér se nachází kdekoliv v administrátorské sekci obrazovce Administration.

**Výstupní podmínky**

Upravená přihláška uživatele.

**Základní scénář – Úprava rozpracované přihlášky**

| Krok | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Klikne na tlačítko "Applications” v postranní liště. |
| 2   | Systém | Zobrazí obrazovku “Administration – Applications”, na které se zobrazí seznam všech rozpracovaných a dokončených přihlášek. |
| 3   | Aktér | Klikne na tlačítko “EDIT” u přihlášky, kterou chce upravit.  <br>(může upravovat rozdělané i dokončené přihlášky.) |
| 4   | Systém | Zobrazí obrazovku “Administration – Application – Person Information”.<br><br>Na této obrazovce lze editovat osobní údaje uživatele, který přihlášku založil.  <br>Atributy k editaci:  <br>First Name, Last Name, Gender, Nationality, Birth Date, Birth Place, Email, Phone, Passport Number, Highest Education Level |
| 5   | Aktér | Edituje potřebné údaje Personal Information, zadává validní hodnoty a klikne na tlačítko “CONTINUE”. |
| 6   | Systém | Validuje vyplnění polí a formát. Zobrazí obrazovku “Administration – Application – Adresses a z přihlášky uživatele dotáhne údaje o adrese trvalého pobytu (“Permanent address")  <br>Je-li vyplněná i Kontaktní adresa zobrazí i tu. |
| 7   | Aktér | Edituje potřebné údaje údaje, zadává validní hodnoty a klikne na tlačítko “CONTINUE”. |
| 8   | Systém | Validuje vyplnění polí a formát. Zobrazí obrazovku “Administration – Application – Previous Study” a z přihlášky uživatele dotáhne vyplněné údaje o předchozím vzdělání. |
| 9   | Aktér | Edituje potřebné údaje údaje, zadává validní hodnoty a klikne na tlačítko “CONTINUE”. |
| 10  | Systém | Validuje vyplnění polí a formát. Zobrazí obrazovku “Administration – Application – Services”, kde jsou zaškrtnuté check-boxy podle vyplnění uživatele z přihlášky. |
| 11  | Aktér | Edituje zvolené checkboxy. Klikne na tlačítko “CONTINUE” |
| 12  | Systém | Zobrazí obrazovku “Administration – Application – Attachments”, kde se zobrazí nahrané přílohy od uživatele, pokud nějaké nahrál. |
| 13  | Aktér | Nahraje nebo maže přílohy k přihlášce. Klikne na tlačítko “SUBMIT”. |
| 14  | Systém | Validuje nahraní příloh a jejich formát.<br><br>Uloží přihlášku ke studijnímu programu. Zobrazí obrazovku “Administration – Applications”.<br><br>Zobrazí informativní hlášku o úspěšném provedení operace: Application was send successfully |

**Základní scénář 2 - úprava dokončené přihlášky**

| Krok | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Klikne na tlačítko "Applications” v postraní liště. |
| 2   | Systém | Zobrazí obrazovku “Administration – Applications”, na které se zobrazí seznam všech rozpracovaných a dokončených přihlášek. |
| 3   | Aktér | Klikne na tlačítko “EDIT” u přihlášky, kterou chce upravit.  <br>(může upravovat rozdělané i dokončené přihlášky.) |
| 4   | Systém | Zobrazí obrazovku “Administration – Application - Application Info”. Kde může aktér změnit studijní program. |
| 5   | Aktér | Edituje potřebné údaje a klikne na “Person Information” v horní liště. |
| 6   | Systém | Zobrazí obrazovku “Administration – Application – Person Information”.<br><br>Na této obrazovce lze editovat osobní údaje uživatele, který přihlášku založil.  <br>Atributy k editaci:  <br>First Name, Last Name, Gender, Nationality, Birth Date, Birth Place, Email, Phone, Passport Number, Highest Education Level |
| 7   | Aktér | Edituje potřebné údaje Person information, zadává validní údaje a klikne na “Address” v horní liště. |
| 8   | Systém | Zobrazí obrazovku “Administration – Application – Adresses a z přihlášky uživatele dotáhne údaje o adrese trvalého pobytu (“Permanent address)  <br>Je-li vyplněná i Kontaktní adresa zobrazí i tu. |
| 9   | Aktér | Edituje potřebné údaje údaje, zadává validní údaje a klikne na “Previous Study” v horní liště. |
| 10  | Systém | Zobrazí obrazovku “Administration – Application – Previous Study” a z přihlášky uživatele dotáhne vyplněné údaje o předchozím vzdělání. |
| 11  | Aktér | Edituje potřebné údaje údaje, zadává validní údaje a klikne na “Services” v horní liště. |
| 12  | Systém | Zobrazí obrazovku “Administration – Application – Services”, kde jsou zaškrtnuté check-boxy podle vyplnění uživatele z přihlášky. |
| 13  | Aktér | Edituje zvolené checkboxy. Klikne na “Attachments” v horní liště |
| 14  | Systém | Zobrazí obrazovku “Administration – Application – Attachments”, kde se zobrazí nahrané přílohy od uživatele. |
| 15  | Aktér | Nahraje nebo maže přílohy k přihlášce. Klikne na tlačítko “SAVE”. |
| 16  | Systém | Validuje vyplnění polí, formát, nahrání příloh a jejich formát.<br><br>Uloží upravenou dokončenou přihlášku ke studijnímu programu. Zobrazí obrazovku “Administration – Application - Application Info”.<br><br>Zobrazí informativní hlášku o úspěšném provedení operace: Application updated successfully. |

**Alternativní scénář AS1 - 1 - Odstranění přihlášky**

| Krok | Role | Akce |
| --- | --- | --- |
| 3a1 | Aktér | Klikne na tlačítko “Delete” u přihlášky, kterou chce odstranit. |
| 3a2 | Systém | Zobrazí modální okno s potvrzením o odstranění.<br><br>Nadpis - Delete confirmation<br><br>Text – Are you sure you want to delete this item?<br><br>Možnosti – CLOSE WINDOW, DELETE, X |
| 3a3 | Aktér | Klikne na tlačítko “DETETE”. |
| 3a4 | Systém | Odstraní přihlášku na vysokou školu a zůstane na obrazovkce “Administration – Applications”.<br><br>Zobrazí informační hlášku o úspěšném provedení operace: Application deleted successfully. |

**Alternativní scénář AS2 - 2 - Zrušení úprav dokončené přihlášky**

| Krok | Role | Akce |
| --- | --- | --- |
| 5b1, 7b1, 9b1, 11b1, 13b1, 15b1 | Aktér | Klikne na jakékoliv jiné tlačítko, které se netýká správy přihlášek. |
| Xb2 | Systém | Neuloží žádné úpravy provedené uživatelem. Zobrazí příslušnou obrazovku podle stisknutého tlačítka. |

**Alternativní scénář AS1 - 3 - Neodstranění přihlášky**

| Krok | Role | Akce |
| --- | --- | --- |
| 3c1 | Aktér | Klikne na tlačítko “DELETE” u přihlášky, kterou chce odstranit. |
| 3c2 | Systém | Zobrazí modální okno s potvrzením o odstranění.<br><br>Nadpis - Delete confirmation<br><br>Text – Are you sure you want to delete this item?<br><br>Možnosti – CLOSE WINDOW, DELETE, X |
| 3c3 | Aktér | Klikne na tlačítko “CLOSE WINDOW” nebo “X”. |
| 3c4 | Systém | Neprovede žádnou změnu a zůstane na obrazovkce “Administration – Applications”. |

**Alternativní scénář AS1 - 4 - Odstranění rozpracované přihlášky ve formuláři**

| Krok | Role | Akce |
| --- | --- | --- |
| 5d1, 7d1, 9d1, 11d1, 13d1 | Aktér | Klikne na tlačítko “CANCEL”. |
| Xd2 | Systém | Zobrazí modální okno s potvrzením o odstranění.<br><br>Nadpis - Delete application form<br><br>Text – Are you sure you want to cancel the application?<br><br>Možnosti – Close window, Delete application form, X |
| Xd3 | Aktér | Klikne na tlačítko “Delete”. |
| Xd4 | Systém | Odstraní rozpracovanou přihlášu. Zobrazí obrazovku “Administration – Applications”<br><br>Zobrazí hlášku o úspěšném provedení operace: Application cancelled successfully. |

**Alternativní scénář AS1 - 5 - Neodstranění rozpracované přihlášky ve formuláři**

| Krok | Role | Akce |
| --- | --- | --- |
| 3e1, 5e1, 7e1, 9e1, 11e1, 13e1 | Aktér | Klikne na tlačítko “CANCEL”. |
| Xe2 | Systém | Zobrazí modální okno s potvrzením o odstranění.<br><br>Nadpis - Delete application form<br><br>Text – Are you sure you want to cancel the application?<br><br>Možnosti – Close window, Delete application form, X |
| Xe3 | Aktér | Klikne na tlačítko “Close window” nebo “X”. |
| Xe4 | Systém | Neprovede žádnou změnu a zůstane na stejné obrazovkce. |

**Alternativní scénář AS1 – 6 - Nevyplnění povinných polí u Person Information u rozpracované přihlášky**

<table><tbody><tr><th><p>Krok</p></th><th><p>Role</p></th><th><p>Akce</p></th></tr><tr><td><p>5f1</p></td><td><p>Aktér</p></td><td><p>Nechá některý atribut nevyplněný a stiskne tlačítko “CONTINUE”.</p></td></tr><tr><td><p>5f2</p></td><td><p>Systém</p></td><td><p>Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.<br>Neprovede žádné změny a zůstane na stejné obrazovce.</p><p>Zobrazí chybovou hlášku:</p><ul><li>Není-li vyplněno pole First Name zobrazí: First Name field is required.</li><li>Není-li vyplněno pole Last Name zobrazí: Last Name field is required.</li><li>Není-li vyplněno pole Gender zobrazí: Gender is required.</li><li>Není-li vyplněno pole Birth Date zobrazí: Birth date field is required.</li><li>Není-li vyplněno pole Birth Place zobrazí: Birth place is required.</li><li>Není-li vyplněno pole Phone zobrazí: Phone number is invalid.</li><li>Není-li vyplněno pole Passport Number zobrazí: Passport number is required.</li><li>Není-li vyplněno pole Email zobrazí: The Email field is required.</li></ul></td></tr></tbody></table>

**Alternativní scénář AS1-7 – Nevyplnění povinných polí u Address u rozpracované přihlášky**

<table><tbody><tr><th><p>Krok</p></th><th><p>Role</p></th><th><p>Akce</p></th></tr><tr><td><p>7g1</p></td><td><p>Aktér</p></td><td><p>Nechá některý atribut nevyplněný a stiskne tlačítko “CONTINUE”.</p></td></tr><tr><td><p>7g2</p></td><td><p>Systém</p></td><td><p>Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.<br>Neprovede žádné změny a zůstane na stejné obrazovce.</p><p>Zobrazí chybovou hlášku:</p><ul><li>Není-li vyplněno pole Street (u Permanent Address) zobrazí: The permanent street field is required.</li><li>Není-li vyplněno pole City (u Permanent Address) zobrazí: The permanent city field is required.</li><li>Není-li vyplněno pole ZIP Code (u Permanent Address) zobrazí: The permanent zip field is required.</li><li>Není-li vyplněno pole Street (u Contact Address) zobrazí: The permanent street field is required.</li><li>Není-li vyplněno pole City (u Contact Address) zobrazí: The permanent city field is required.</li><li>Není-li vyplněno pole ZIP Code (u Contact Address) zobrazí: The permanent zip field is required.</li></ul></td></tr></tbody></table>

**Alternativní scénář AS1 – 8 - Nevyplnění povinných polí u Previous Study u rozpracované přihlášky**

<table><tbody><tr><th><p>Krok</p></th><th><p>Role</p></th><th><p>Akce</p></th></tr><tr><td><p>9h1</p></td><td><p>Aktér</p></td><td><p>Nechá některý atribut nevyplněný a stiskne tlačítko “CONTINUE”.</p></td></tr><tr><td><p>9h2</p></td><td><p>Systém</p></td><td><p>Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.<br>Neprovede žádné změny a zůstane na stejné obrazovce.</p><p>Zobrazí chybovou hlášku:</p><p>Pro Previous Study: University:</p><ul><li>Není-li vyplněno pole University Name zobrazí: University Name is required.</li><li>Není-li vyplněno pole Field of Study zobrazí: Field of Study is required.</li><li>Není-li vyplněno pole Study Branch zobrazí: Study Branch is required.</li><li>Není-li vyplněno pole Start Date zobrazí: Start date must be in DD-MM-YYYY format.</li><li>Není-li vyplněno pole End Date zobrazí: End date must be in DD-MM-YYYY format.</li><li>Není-li vyplněno pole University Country zobrazí: University Country is required.</li></ul><p>Pro Previous Study: High School:</p><ul><li>Není-li vyplněno pole School Name zobrazí: School Name is required.</li><li>Není-li vyplněno pole School Country zobrazí: School Country is required.</li><li>Není-li vyplněno pole End Date zobrazí: End date must be in DD-MM-YYYY format.</li></ul></td></tr></tbody></table>

**Alternativní scénář AS2 – 9 - Nevyplnění povinných polí u dokončené přihlášky**

<table><tbody><tr><th><p>Krok</p></th><th><p>Role</p></th><th><p>Akce</p></th></tr><tr><td><p>15i1</p></td><td><p>Aktér</p></td><td><p>Nevyplnil v předchozích krocích některý z povinných údajů a klikne na tlačítko “SAVE”</p></td></tr><tr><td><p>15i2</p></td><td><p>Systém</p></td><td><p>Validuje vyplnění polí, formát, nahraní příloh a jejich formát.</p><p>Zůstane na stejné obrazovce.</p><p>Zobrazí pod příslušnými poli chybovou hlášku:</p><p>U Person Information zobrazí:</p><ul><li>Není-li vyplněno pole First Name zobrazí: First Name field is required.</li><li>Není-li vyplněno pole Last Name zobrazí: Last Name field is required.</li><li>Není-li vyplněno pole Gender zobrazí: Gender is required.</li><li>Není-li vyplněno pole Birth Date zobrazí: Birth date field is required.</li><li>Není-li vyplněno pole Birth Place zobrazí: Birth place is required.</li><li>Není-li vyplněno pole Phone zobrazí: Phone number is invalid.</li><li>Není-li vyplněno pole Passport Number zobrazí: Passport number is required.</li><li>Není-li vyplněno pole Email zobrazí: The Email field is required.</li></ul><p>U Address zobrazí:</p><ul><li>Není-li vyplněno pole Street (u Permanent Address) zobrazí: The permanent street field is required.</li><li>Není-li vyplněno pole City (u Permanent Address) zobrazí: The permanent city field is required.</li><li>Není-li vyplněno pole ZIP Code (u Permanent Address) zobrazí: The permanent zip field is required.</li><li>Není-li vyplněno pole Street (u Contact Address) zobrazí: The permanent street field is required.</li><li>Není-li vyplněno pole City (u Contact Address) zobrazí: The permanent city field is required.</li><li>Není-li vyplněno pole ZIP Code (u Contact Address) zobrazí: The permanent zip field is required.</li></ul><p>U Previous Study zobrazí:</p><p>Pro Previous Study: University:</p><ul><li>Není-li vyplněno pole University Name zobrazí: University Name is required.</li><li>Není-li vyplněno pole Field of Study zobrazí: Field of Study is required.</li><li>Není-li vyplněno pole Study Branch zobrazí: Study Branch is required.</li><li>Není-li vyplněno pole Start Date zobrazí: Start date must be in DD-MM-YYYY format.</li><li>Není-li vyplněno pole End Date zobrazí: End date must be in DD-MM-YYYY format.</li><li>Není-li vyplněno pole University Country zobrazí: University Country is required.</li></ul><p>Pro Previous Study: High School:</p><ul><li>Není-li vyplněno pole School Name zobrazí: School Name is required.</li><li>Není-li vyplněno pole School Country zobrazí: School Country is required.</li><li>Není-li vyplněno pole End Date zobrazí: End date must be in DD-MM-YYYY format.</li></ul></td></tr></tbody></table>

**Alternativní scénář AS1 – 10 - Nahrání příloh nepovoleného formátu**

| Krok | Role | Akce |
| --- | --- | --- |
| 13j1 | Aktér | Nahraje přílohu v chybném formátu a klikne na tlačítko "CONTINUE”. |
| 13j2 | Systém | Validuje nahrání příloh a formát příloh akceptované v aplikaci.<br><br>Neuloží nahrané přílohy. Zůstane na obrazovce “Administration – Application – Attachments.<br><br>Zobrazí chybovou hlášku: Please upload all required attachments. Ensure files are in the correct format. Some files have invalid formats. |

**Alternativní scénář AS1 – 11 - Chybný formát data narození**

| Krok | Role | Akce |
| --- | --- | --- |
| 5k1 | Aktér | Vyplní pole Birth Date nevalidním formátem. |
| 5k2 | Systém | Validuje vyplnění polí.<br><br>Neuloží zadané údaje. Zůstane na obrazovce “Administration – Application – Person Information”.<br><br>Zobrazí chybovou hlášku: Birth date must be in DD-MM-YYYY format.<br><br>Kontroluje, že datum má formát DD-MM-YYYY. |

**Alternativní scénář AS1 – 12 - Chybný formát Start Date a End Date u Prevous Study**

| Krok | Role | Akce |
| --- | --- | --- |
| 10l1 | Aktér | Vyplní pole Start Date nebo End Date nevalidním formátem. |
| 10l2 | Systém | Validuje vyplnění polí.<br><br>Neuloží zadané údaje. Zůstane na obrazovce “Administration – Application – Previous Study”.<br><br>Zobrazí chybovou hlášku: End date must be in DD-MM-YYYY format.<br><br>Kontroluje, že datum má formát DD-MM-YYYY. |

**Alternativní scénář AS1 - 13 - Chybný formát telefonu**

| Krok | Role | Akce |
| --- | --- | --- |
| 5m1 | Aktér | Vyplní pole Phone nevalidním formátem. |
| 5m2 | Systém | Validuje vyplnění polí.<br><br>Neuloží zadané údaje. Zůstane na obrazovce “Administration – Application – Person Information”.<br><br>Zobrazí chybovou hlášku: Phone number is invalid.<br><br>Kontroluje, že telefon obsahuje pouze čísla, má alespoň devět znaků a může obsahovat předčíslí. |