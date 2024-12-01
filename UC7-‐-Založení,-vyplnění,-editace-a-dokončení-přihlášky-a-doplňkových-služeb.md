**Název případu užití**

Založení, vyplnění, editace a dokončení přihlášky a doplňkových služeb

**Identifikace případu užití**

UC7

**Identifikace obrazovek, které se vztahují k případu užití**

Programme , Application Form – Personal Information, Application Form - Addresses, Application Form – Previous Study, Application Form - Services, Application Form – Attachments, Application Form – Summary, Profile – Your Applications 

**Cíl případu užití**

Cílem je umožnit registrovanému uživateli přihlásit se na studijní program.

**Primární aktér(ři)**

Registrovaný uživatel

**Pomocný aktér(ři)**

**Vstupní podmínky**

Uživatel se nachází na obrazovce “Programme”.

**Výstupní podmínky**

Stav přihlášky je dokončená a odeslána, registrovanému uživateli systém odešle e-mailové potvrzení o podání přihlášky ke studijnímu programu.  

**Základní scénář**

| Krok | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Klikne na tlačítko “APPLY” v základních údajích o studijním programu. |
| 2   | Systém | Založí novou přihlášku ke studijnímu programu, zobrazí obrazovku “Aplication Form – Personal Information”, připojí do názvu této obrazovky název studijního programu a dotáhne údaje o registrovaném uživateli:  <br><br>Předvyplněná pole:   <br>First Name, Last Name, Gender, Nationality, Birth Date, Birth Place, Email, Phone, Passport Number, Highest Education Level |
| 3   | Aktér | Edituje potřebné údaje, zadává validní hodnoty, klikne na check-box ”I agree to the Terms and Conditions and Privacy policy.” a klikne na tlačítko “CONTINUE”. |
| 4   | Systém | Validuje vyplnění povinných polí a formátu, uloží rozpracovanou přihlášku ke studijnímu programu do Applications v uživatelském profilu, uloží zadaná data do databáze a do uživatelského profilu, stav přihlášky: rozpracovaná. |
| 5   | Systém | Zobrazí obrazovku “Application Form - Addresses” a z uživatelského profilu registrovaného uživatele dotáhne údaje o adrese trvalého pobytu (“Permanent Address”)  <br><br>Z uživatelského profilu registrovaného uživatele dotáhne údaje o Kontaktní adrese, má-li ji registrovaný uživatel vyplněnou. Pokud ji nemá vyplněnou, vyplní se do Sekce Contact Address stejné hodnoty jako u entity Permanent Address. (Sekce Contact Address je skryté) <br><br>&nbsp;<br><br>Pole k editaci: Street, City, ZIP Code, Country |
| 6   | Aktér | Klikne na check-box “The contact address is different from the permanent address”. |
| 7   | Systém | Zobrazí sekci Contact Address. <br><br>&nbsp; |
| 8   | Aktér | Edituje potřebné údaje, zadává validní hodnoty a klikne na tlačítko “CONTINUE”. |
| 9   | Systém | Validuje vyplnění povinných polí a formátu, uloží rozpracovanou přihlášku ke studijnímu programu do Applications v uživatelském profilu, uloží zadaná data do databáze a do uživatelského profilu, stav přihlášky: rozpracovaná. |
| 10  | Systém | Zobrazí obrazovku “Application Form – Previous Study” a z uživatelského profilu registrovaného uživatele dotáhne údaje o předešlém studiu.  Podle vyplnění údaje “Highest Education Level” na obrazovce “Application Form – Personal Information” se doplní a dále nabídne k editaci buď údaje v sekci University nebo v sekci Secondary education. <br><br>Atributy k editaci pro Previous Study: University: University Name, University Country, Start Date, End Date, Field of Study, Study Branch <br><br>Atributy k editaci pro Previous Study: High School: School Name, School Country, End Date |
| 11  | Aktér | Edituje potřebné údaje, zadává validní hodnoty a klikne na tlačítko “CONTINUE”. |
| 12  | Systém | Validuje vyplnění povinných polí a formátu, uloží rozpracovanou přihlášku ke studijnímu programu do Applications v uživatelském profilu, uloží zadaná data do databáze a do uživatelského profilu, stav přihlášky: rozpracovaná. |
| 13  | Systém | Zobrazí obrazovku “Application Form - Services”. |
| 14  | Aktér | Může zaškrtnout žádné, jedno nebo více check-boxů s “Additional services”. |
| 15  | Aktér | Po zaškrtnutí check-box “Other Services to Support your Convenient Daily Life in Czechia”, může do volného textu napsat specifikaci služby/požadavku. |
| 16  | Aktér | Klikne na tlačítko “CONTINUE”. <br><br>&nbsp; |
| 17  | Systém | Validuje vyplnění povinných polí a formátu, uloží rozpracovanou přihlášku ke studijnímu programu do Applications v uživatelském profilu, uloží zadaná data do databáze a do uživatelského profilu, stav přihlášky: rozpracovaná. |
| 18  | Systém | Zobrazí obrazovku “Application Form – Attachments”, na obrazovce jsou označeny přílohy, které byly jako povinné určeny v rámci správy studijního programu. |
| 19  | Aktér | Nahraje přílohy k přihlášce a klikne na tlačítko “CONTINUE”. |
| 20  | Systém | Validuje nahrání příloh, formát příloh akceptované v aplikaci a jejich velikost, uloží rozpracovanou přihlášku ke studijnímu programu do Applications v uživatelském profilu s, uloží zadaná data do databáze a do uživatelského profilu, stav přihlášky: rozpracovaná. <br><br>&nbsp; |
| 21  | Systém | Zpracuje data o celé přihlášce zobrazí obrazovku “Application Form - Summary” – informace o programu a vyplněné přihlášce. |
| 22  | Aktér | Klikne na tlačítko “SUBMIT”. |
| 23  | Systém | Zobrazí stránku: You have successfully submitted your application!. |
| 24  | Systém | Dokončenou přihlášku převede do json formátu, uloží do DB, stav přihlášky: completed. <br><br>Uloží dokončenou přihlášku registrovaného uživatele a k ní přílohy do Applications v uživatelském profilu. <br><br>&nbsp; |
| 25  | Systém | Zasílá registrovanému uživateli potvrzení o dokončení přihlášky na e-mailovou adresu, která je registračním údajem. Emailová zpráva obsahuje detail přihlášky a odkaz do sekce Applications registrovaného uživatele. |
| 26  | Systém | Zasílá na emailovou adresu [info@czecheducation.com](mailto:info@czecheducation.com) notifikaci o podané přihlášce ke studijnímu programu. Email obsahuje detail přihlášky, přílohy přihlášky a odkaz na podanou přihlášku. |

**Alternativní scénář AS1 – Zrušení založené a rozpracované přihlášky**

| Krok | Role | Akce |
| --- | --- | --- |
| 3a1, 6a1, 8a1 11a1, 14a1, 15a1, 16a1, 19a1, 22a1 | Aktér | Klikne na tlačítko “CANCEL” pro zrušení přihlášky. |
| Xa2 | Systém | Zobrazí modální okno s potvrzením o zrušení přihlášky <br><br>&nbsp;<br><br>Nadpis - Delete application form <br><br>Text - Are you sure you want to cancel the application? You will be redirected to home page and application will not be saved. <br><br>Možnosti - Close window, Delete application form, X |
| Xa3 | Aktér | Klikne na tlačítko “Delete application form”. |
| Xa4 | Systém | Smaže založenou přihlášku a její přílohy z Applications v uživatelském profilu.   <br><br>Zobrazí stránku “Find my Education”. |

**Alternativní scénář AS2 – Částečné zrušení rozpracované přihlášky**

| Krok | Role | Akce |
| --- | --- | --- |
| 3b1, 6b1, 8b1 11b1, 14b1, 15b1, 16b1, 19b1, 22b1 | Aktér | Klikne na tlačítko “CANCEL” pro zrušení přihlášky. |
| Xb2 | Systém | Zobrazí modální okno s potvrzením o zrušení přihlášky <br><br>&nbsp;<br><br>Nadpis - Delete application form <br><br>Text - Are you sure you want to cancel the application? You will be redirected to home page and application will not be saved. <br><br>Možnosti - Close window, Delete application form, X |
| Xb3 | Aktér | Klikne na tlačítko “Close window” nebo “X” |
| Xb4 | Systém | Zavře modální okno, zůstane na stejné obrazovce. |

**Alternativní scénář AS3 – Uložení přihlášky a opuštění vyplňování přihlášky**

| Krok | Role | Akce |
| --- | --- | --- |
| 3c1, 6c1, 8c1 11c1, 14c1, 15c1, 16c1, 19c1, 22c1 | Aktér | Klikne na tlačítko “SAVE & EXIT”, kterým se uloží rozpracovaná přihláška. |
| Xc2 | Systém | Zobrazí hlášku: “Application was saved successfully”, uloží do Applications v uživatelském profilu rozpracovanou přihlášku a její přílohy. |
| Xc3 | Systém | Přesměruje registrovaného uživatele na obrazovku “Profile – Your Applications”. |

**Alternativní scénář AS4 – Vrácení zpět na předchozí obrazovku**

| Krok | Role | Akce |
| --- | --- | --- |
| 3d1, 9d1, 12d1, 15d1, 16d1, 17d1, 20d1, 23d1 | Aktér | V každém (vyjma první kroku) uživatelském kroku hlavního scénáře může kliknout na tlačítko “BACK”, kterým se vrátí na předchozí obrazovku. |
| Xd2 | Systém | Nevaliduje vyplněné údaje z obrazovky, ze které se registrovaný uživatel vrátil na předchozí, ani vyplněné údaje neuloží a zobrazí registrovanému uživateli předchozí obrazovku UC7. |

**Alternativní scénář AS5 – Nezaškrtnutí check-box GDPR**

| Krok | Role | Akce |
| --- | --- | --- |
| 3e1 | Aktér | Nezaškrtne check-box  “ <br><br>I agree to the Terms and Conditions and Privacy Policy <br><br>” a klikne na tlačítko “CONTINUE”. |
| 3e2 | Systém | Neuloží data z přihlášky a nezobrazí obrazovku “Application Form - Addresses”. <br><br>Zobrazí chybovou hlášku: “You must accept GDPR to continue.” |

**Alternativní scénář AS6 – Nevyplnění některých povinných údajů v přihlášce u Personal Information**

<table><tbody><tr><th><p>Krok&nbsp;</p></th><th><p>Role&nbsp;</p></th><th><p>Akce&nbsp;</p></th></tr><tr><td><p>3f1&nbsp;</p><p>&nbsp;</p></td><td><p>Aktér&nbsp;</p></td><td><p>Nechá některý atribut nevyplněný a stiskne tlačítko “CONTINUE”.&nbsp;</p></td></tr><tr><td><p>3f2&nbsp;</p></td><td><p>Systém&nbsp;</p></td><td><p>Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.&nbsp;<br>Neprovede žádné změny a zůstane na stejné obrazovce.&nbsp;</p><p>&nbsp;</p><p>Zobrazí chybovou hlášku:&nbsp;</p><ul><li>Není-li vyplněno pole First Name zobrazí: First Name is required.&nbsp;</li><li>Není-li vyplněno pole Last Name zobrazí: Last Name is required.&nbsp;</li><li>Není-li vyplněno pole Gender zobrazí: Gender is required.&nbsp;</li><li>Není-li vyplněno pole Birth Date&nbsp;zobrazí: Birth date must be in DD-MM-YYYY format.&nbsp;</li><li>Není-li vyplněno pole Birth Place zobrazí: Birth place is required.&nbsp;</li><li>Není-li vyplněno pole Phone zobrazí: Phone number is invalid.&nbsp;</li><li>Není-li vyplněno pole Passport Number zobrazí: Passport number is required.&nbsp;</li></ul></td></tr></tbody></table>

**Alternativní scénář AS7 – Nevyplnění některých povinných údajů v přihlášce u Address**

<table><tbody><tr><th><p>Krok&nbsp;</p></th><th><p>Role&nbsp;</p></th><th><p>Akce&nbsp;</p></th></tr><tr><td><p>8g1&nbsp;</p><p>&nbsp;</p></td><td><p>Aktér&nbsp;</p></td><td><p>Nechá některý atribut nevyplněný a stiskne tlačítko “CONTINUE”.&nbsp;</p></td></tr><tr><td><p>8g2&nbsp;</p></td><td><p>Systém&nbsp;</p></td><td><p>Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.&nbsp;<br>Neprovede žádné změny a zůstane na stejné obrazovce.&nbsp;</p><p>&nbsp;</p><p>Zobrazí chybovou hlášku:&nbsp;</p><ul><li>Není-li vyplněno pole Street (u Permanent Address) zobrazí: Street is required.&nbsp;</li><li>Není-li vyplněno pole City (u Permanent Address) zobrazí: City is required.&nbsp;</li><li>Není-li vyplněno pole ZIP Code (u Permanent Address)&nbsp;zobrazí: Zip is required.&nbsp;</li><li>Není-li vyplněno pole Street (u Contact Address) zobrazí: Street is required.&nbsp;</li><li>Není-li vyplněno pole City (u Contact Address) zobrazí: City is required.&nbsp;</li><li>Není-li vyplněno pole ZIP Code (u Contact Address)&nbsp;zobrazí: Zip is required.&nbsp;</li></ul></td></tr></tbody></table>

**Alternativní scénář AS8 – Nevyplnění některých povinných údajů v přihlášce u Previous Study**

<table><tbody><tr><th><p>Krok&nbsp;</p></th><th><p>Role&nbsp;</p></th><th><p>Akce&nbsp;</p></th></tr><tr><td><p>11h1&nbsp;</p></td><td><p>Aktér&nbsp;</p></td><td><p>Nechá některý atribut nevyplněný a stiskne tlačítko “CONTINUE”.&nbsp;</p></td></tr><tr><td><p>11h2&nbsp;</p></td><td><p>Systém&nbsp;</p></td><td><p>Ověří, že jsou povinné atributy vyplněné a že je v polích správný formát.&nbsp;<br>Neprovede žádné změny a zůstane na stejné obrazovce.&nbsp;</p><p>&nbsp;</p><p>Zobrazí chybovou hlášku:&nbsp;</p><p>Pro Previous Study: University:&nbsp;</p><ul><li>Není-li vyplněno pole University Name zobrazí: University Name is required.&nbsp;</li><li>Není-li vyplněno pole Field of Study zobrazí: Field of study is required.&nbsp;</li><li>Není-li vyplněno pole&nbsp;Study Branch&nbsp;zobrazí: Specialization is required.&nbsp;</li><li>Není-li vyplněno pole Start Date zobrazí: Start date must be in DD-MM-YYYY format.&nbsp;</li><li>Není-li vyplněno pole End Date zobrazí: End date must be in DD-MM-YYYY format.&nbsp;</li><li>Není-li vyplněno pole University Country zobrazí: University Country is required.&nbsp;</li></ul><p>Pro Previous Study: High School&nbsp;</p><ul><li>Není-li vyplněno pole School Name zobrazí: School Name is required.&nbsp;</li><li>Není-li vyplněno pole School Country zobrazí: School Country is required.&nbsp;</li><li>Není-li vyplněno pole End Date zobrazí: End date must be in DD-MM-YYYY format.&nbsp;</li></ul></td></tr></tbody></table>

**Alternativní scénář AS9 - Nenahrání některých povinných příloh**

| Krok | Role | Akce |
| --- | --- | --- |
| 19i1 | Aktér | Nenahraje všechny požadované přílohy povinné ke studijnímu programu a klikne na tlačítko "CONTINUE”. |
| 19i2 | Systém | Validuje nahrání příloh a formát příloh.<br><br>Neuloží nahrané přílohy. Zůstane na obrazovce “Application Form – Attachments”. <br><br>Zobrazí chybovou hlášku: Please upload all required attachments. Ensure files are in the correct format. |

**Alternativní scénář AS10 - Nahrání příloh nepovoleného formátu**

| Krok | Role | Akce |
| --- | --- | --- |
| 19j1 | Aktér | Nahraje přílohu v chybném formátu a klikne na tlačítko "CONTINUE”. |
| 19j2 | Systém | Validuje nahrání příloh a formát příloh akceptované v aplikaci.  <br><br>Neuloží nahrané přílohy. Zůstane na obrazovce “Application Form – Attachments”. <br><br>Zobrazí chybovou hlášku: Please upload all required attachments. Ensure files are in the correct format. Some files have invalid formats. |

**Alternativní scénář AS11 - Vstup do rozpracované přihlášky z profilu**

| Krok | Role | Akce |
| --- | --- | --- |
| 1k1 | &nbsp;Aktér | Klikne na ikonu uživatelského profilu (na své uživatelské jméno) v horní liště obrazovky a vybere tlačítko “Profile”. |
| 1k2 | Systém | Zobrazí obrazovku “Account Information”. |
| 1k3 | Aktér | Klikne na záložku Applications v levém menu. |
| 1k4 | Systém | Zobrazí obrazovku „Profile – Your Applications“, kde je seznam dokončených a rozpracovaných přihlášek. |
| 1k5 | Aktér | Klikne na tlačítko „CONTINUE“ u rozpracované přihlášky. |
| 1k6 | Systém | Otevře rozpracovanou přihlášku na kroku, ve kterém byla uložena. |

**Alternativní scénář AS12 - Chybný formát data narození**

| Krok | Role | Akce |
| --- | --- | --- |
| 3l1 | Aktér | Vyplní pole Birth Date nevalidním formátem. |
| 3l2 | Systém | Validuje vyplnění polí. <br><br>Neuloží zadané datum. Zůstane na obrazovce “Application form – Personal Information”. <br><br>Zobrazí chybovou hlášku: Birth date must be in DD-MM-YYYY format. <br><br>Kontroluje, že datum má formát DD-MM-YYYY. |

**Alternativní scénář AS13 - Chybný formát telefonu**

| Krok | Role | Akce |
| --- | --- | --- |
| 3m1 | Aktér | Vyplní pole Phone nevalidním formátem. |
| 3m2 | Systém | Validuje vyplnění polí. <br><br>Neuloží zadané telefonní číslo. Zůstane na obrazovce “Application form – Personal Information”. <br><br>Zobrazí chybovou hlášku: Phone number is invalid. <br><br>Kontroluje, že telefon obsahuje pouze čísla, má alespoň devět znaků a může obsahovat předčíslí. |

**Alternativní scénář AS14 - Chybný formát Start Date a End Date u Prevous Study**

| Krok | Role | Akce |
| --- | --- | --- |
| 10n1 | Aktér | Vyplní pole Start Date nebo End Date nevalidním formátem. |
| 10n2 | Systém | Validuje vyplnění polí. <br><br>Neuloží zadané datum. Zůstane na obrazovce “Application Form – Previous Study”. <br><br>Zobrazí chybovou hlášku: End date must be in DD-MM-YYYY format. <br><br>Kontroluje, že datum má formát DD-MM-YYYY. |

**Alternativní scénář AS15 - Nevyplnění volného pole u Services**

| Krok | Role | Akce |
| --- | --- | --- |
| 15o1 | Aktér | Nevyplní volné pole na dodatečnou službu a klikne na tlačítko "CONTINUE". |
| 15o2 | Systém | Validuje vyplnění polí. Zobrazí chybovou hlášku: The Other Services to Support your Convenient Daily Life in Czechia is required. |