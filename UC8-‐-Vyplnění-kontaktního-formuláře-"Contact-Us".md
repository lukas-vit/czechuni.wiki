**Název případu užití**

Vyplnění kontaktního formuláře "Contact Us"

**Identifikace případu užití**

UC8

**Identifikace obrazovek, které se vztahují k případu užití**

Programme, Find your Education, Contact Us

**Cíl případu užití**

Umožnit aktérovi kontaktovat společnost Czech Education s otázkou nebo žádostí o pomoc.

**Primární aktér(ři)**

Přihlášený uživatel, Nepřihlášený uživatel, Neregistrovaný uživatel

**Pomocný aktér(ři)**

**Vstupní podmínky**

Aktér se nachází na obrazovce “Find your Education“ a klikne na tlačíko Contact us na horní liště, nebo se nachází na obrazovce “Programme“.

**Výstupní podmínky**

Po vyplnění kontaktního formuláře a jeho uzavření přes tlačítko “Send” aplikací zasílán na e-mailovou adresu [info@czecheducation.com](mailto:info@czecheducation.com) e-mail s vyplněnými poli kontaktního formuláře.

**Základní scénář 1 - vyplnění formuláře Contact us - Přihlášený uživatel**

| Krok | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Klikne na tlačítko “Contact us” v horní liště obrazovky "Find your Education” nebo se nachází na na detailu studijního programu (Obrazovka Programme). |
| 2   | Systém | Zobrazí obrazovku “Contact Us”. |
| 3   | Aktér | Do pole “Question” napíše svůj dotaz. |
| 4   | Aktér | Klikne na tlačítko “SEND”. |
| 5   | Systém | Validuje vyplněné povinné pole Question, není-li vyplněné, dotaz neodešel. |
| 6   | Systém | Odešle na e-mailovou adresu [info@czecheducation.com](mailto:info@czecheducation.com) e-mail s vyplněnými poli kontaktního formuláře. |
| 7   | Systém | Zavře obrazovku “Contact Us” a zobrazí obrazovku “Find your Education”. |

**Základní scénář 2 - vyplnění Contact Us Form a registrace - Neregistrovaný uživatel**

| Kroky | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Klikne na tlačítko “Contact us” v horní liště obrazovky “Find your Education” nebo se nachází na na detailu studijního programu (Obrazovka Programme). |
| 2   | Systém | Zobrazí obrazovku “Contact Us Form”. |
| 3   | Aktér | Vyplní registrační údaje v okně “Contact Us Form”((First name, Last name, Email, Phone,). |
| 4   | Aktér | Zaškrtne check-box “I want to register”. |
| 5   | Systém | Zobrazí prázdná registrační pole.<br><br>Zobrazí navíc pole Highest Educational Level, Nationality, Password, Confirm Password |
| 6   | Aktér | Vyplní nově zobrazená pole. |
| 7   | Aktér | Do pole “Question” napíše svůj dotaz. |
| 8   | Aktér | Klikne na tlačítko “SEND”. |
| 9   | Systém | Validuje vyplněná povinná pole.<br><br>Systém kontroluje: Povinnost údajů, totožnost hesla a znaky (heslo musí mít alespoň 8 znaků, malé veké znaky a speciální znaky), duplicitu emailů |
| 10  | Systém | Odešle na e-mailovou adresu [info@czecheducation.com](mailto:info@czecheducation.com) e-mail s vyplněnými poli kontaktního formuláře. |
| 11  | Systém | Zašle uživateli email, kde musí uživatel potvrdit svou registraci. |
| 12  | Aktér | Klikne na odkaz v e-mailu. |
| 13  | Systém | Zavře obrazovku “Contact Us Form” a zobrazí obrazovku “Find Your Education” a přihlásí uživatele. |

**Základní scénář 3 - nezaškrtnutí check-box “I want to register” - Neregistrovaný uživatel, nepřihlášený uživatel**

| Krok | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Klikne na tlačítko “Contact Us” v horní liště obrazovky “Find your Education” nebo se nachází na na detailu studijního programu (Obrazovka Programme). |
| 2   | Systém | Zobrazí obrazovku “Contact Us Form”. |
| 3   | Aktér | Vyplní registrační údaje v okně “Contact Us Form”((First name, Last name, Email, Phone). |
| 4   | Aktér | Nezaškrtne check-box “I want to register”. |
| 5   | Aktér | Do pole “Question” napíše svůj dotaz. |
| 6   | Aktér | Klikne na tlačítko “SEND”. |
| AS2-5 | Systém | Zvaliduje vyplnění povinných polí. |
| AS2-6 | Systém | Odešle na e-mailovou adresu [info@czecheducation.com](mailto:info@czecheducation.com) e-mail s vyplněnými poli kontaktního formuláře. |
| AS2-7 | Systém | Zavře obrazovku “Contact us Form” a zobrazí obrazovku “Find your Education”. |

**Alternativní scénář AS2-1 - Nevyplnění registračních údajů - Neregistrovaný uživatel**

| Krok | Role | Akce |
| --- | --- | --- |
| 3a1 | Aktér | Zaškrtne check-box “I want to register” |
| 3a2 | Aktér | Nevyplní některá ze zobrazených polí a stiskne tlačítko “SEND” |
| 3a3 | Systém | Neodešle dotaz, neuloží údaje a neodešle email s vyplněnými údaji.  <br>Zobrazí chybovou hlášku:<br><br>Je-li nevyplněno pole Question zobrazí: Question is required.  <br>Je-li nevyplněno pole First Name zobrazí: First Name is required.<br><br>Je-li nevyplněno pole Last Name zobrazí: Last Name is required.<br><br>Je-li nevyplněno pole Email zobrazí: Email is invalid.<br><br>Je-li nevyplněno pole phone zobrazí: Phone number is invalid.<br><br>Je-li nevyplněno pole Highest Education Level zobrazí: Highest Education Level is required.<br><br>Je-li nevyplněno pole Nationality zobrazí: Nationality is required.<br><br>Je-li nevyplněno Password zobrazí: Password must contain at least 8 characters, including one uppercase letter, one lowercase letter, and one number. |

**Alternativní scénář AS2-2 - Chybný formát emailu - Neregistrovaný uživatel**

| Krok | Role | Akce |
| --- | --- | --- |
| 3b1 | Aktér | Zaškrtne check-box “I want to register” |
| 3b2 | Aktér | Vyplní všechny pole kromě Email validními údaji. Do pole Email zadá chybný formát. |
| 3b3 | Systém | Zvaliduje vyplněné údaje (U emailu kontoluje fomát : ({alespoň jeden znak}@{alespoň jeden znak}.{alespoň jeden znak}).Neodešle dotaz, neuloží údaje a neodešle email s vyplněnými údaji.  <br>Zobrazí chybovou hlášku: Email is invalid. |

**Alternativní scénář AS2-3 - Chybný formát telefonu - Neregistrovaný uživatel**

| Krok | Role | Akce |
| --- | --- | --- |
| 3c1 | Aktér | Zaškrtne check-box “I want to register” |
| 3c2 | Aktér | Vyplní všechny pole kromě Phone validními údaji. Do pole Phone zadá chybný formát. |
| 3c3 | Systém | Zvaliduje vyplněné údaje (U telefonu kontruloje že jsou zadané pouze čísla, že pole není prázdné a že řetězec čísel má alespoň 9 čísel, může obsahovat i předvolbu).  <br>Zobrazí chybovou hlášku: Phone number is invalid.  <br>Neodešle dotaz, neuloží údaje a neodešle email s vyplněnými údaji. |

**Alternativní scénář AS2-4 - Chybný formát hesla - Neregistrovaný uživatel**

| Krok | Role | Akce |
| --- | --- | --- |
| 3d1 | Aktér | Zaškrtne check-box “I want to register” |
| 3d2 | Aktér | Vyplní všechny pole kromě Password validními údaji. Do pole password zadá chybný formát. |
| 3d3 | Systém | Zvaliduje vyplněné údaje (U hesla kontroluje, aby mělo alespoň 8 znaků, obsahovalo alespoň jedno velké písmeno, jedno malé písmeno a alespoň jedno číslo).  <br>Zobrazí chybovou hlášku: Password must contain at least 8 characters, including one uppercase letter, one lowercase letter, and one number.<br><br>Neodešle dotaz, neuloží údaje a neodešle email s vyplněnými údaji. |

**Alternativní scénář AS2-5 - Neshodné potvrzení hesla - Neregistrovaný uživatel**

| Krok | Role | Akce |
| --- | --- | --- |
| 3e1 | Aktér | Zaškrtne check-box “I want to register” |
| 3e2 | Aktér | Vyplní všechny pole kromě Confirm Password validními údaji. Do pole Confirm Password zadá jiný řetězec než do pole Password. |
| 3e3 | Systém | Zvaliduje vyplněné údaje U Confirm Password kontroluje, že je shodné s Password)  <br>Zobrazí chybovou hlášku: Passwords do not match.  <br>Neodešle dotaz, neuloží údaje a neodešle email s vyplněnými údaji. |