**Název případu užití**

Registrace uživatele

**Identifikace případu užití**

UC1

**Identifikace obrazovek, které se vztahují k případu užití**

Registration, Find your education, Terms and conditions, Privacy Policy

**Cíl případu užití**

Cílem případu užití je umožnit neregistrovanému uživateli registraci.

**Primární aktér(ři)**

Neregistrovaný uživatel

**Pomocný aktér(ři)**

**Vstupní podmínky**

Neregistrovaný uživatel se nachází na webových stránkách na libovolné obrazovce.

**Výstupní podmínky**

Uživatel je zaregistrovaný a je informován o úspěšné registraci a následně je přesměrován obrazovku "Find your Education”.

**Základní scénář**

| Krok | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Klikne na tlačítko „REGISTER“ na horní liště. |
| 2   | Systém | Zobrazí obrazovku “Registration”, kde jsou prázdná pole k vyplnění.<br><br>Pole: First name, Last name, E-mail, Phone, Highest Education Level, Nationality, Password, Confirm password |
| 3   | Aktér | Vyplní prázdná pole nebo vybere údaje z nabídky (dropdown). |
| 4   | Aktér | Klikne na tlačítko „REGISTER“. |
| 5   | Systém | Zvaliduje vyplněné údaje a uloží je do databáze.<br><br>Systém kontroluje: Povinnost údajů, Shodu polí Password a Confirm Password a znaky (heslo musí mít alespoň 8 znaků, malá a veká písmena a speciální znaky), Duplicitu emailů |
| 6   | Systém | Pokud je kontrola v pořádku, zašle uživateli email, kde musí uživatel potvrdit svou registraci . |
| 7   | Aktér | Klikne na odkaz v e-mailu. |
| 8   | Systém | Zobrazí obrazovku "Find your Education” a přihlásí uživatele. |

**Alternativní scénář AS1 – Zobrazení Terms and Conditions**

| Krok | Role | Akce |
| --- | --- | --- |
| 3a1 | Aktér | Klikne na odkaz „Terms and Conditions” |
| 3a2 | Systém | Zobrazí obrazovku “Terms and conditions”. |
| 3a3 | Aktér | Může si přečíst Terms and Conditions<br><br>Klikne na tlačítko “REGISTER”. |
| 3a4 | Systém | Zobrazí opětovně obrazovku “Registration”. |
| 3   | Aktér | Pokračuje krokem 3 v Základním scénáři. |

**Alternativní scénář AS2 – Zobrazení Privacy policy**

| Krok | Role | Akce |
| --- | --- | --- |
| 3b1 | Aktér | Klikne na odkaz „Privacy policy” |
| 3b2 | Systém | Přesune uživatele na obrazovku Privacy policy |
| 3b3 | Aktér | Může si přečíst Privacy policy<br><br>Klikne tlačítko “REGISTER”. |
| 3b4 | Systém | Přesune uživatele zpět na stránku “Registration”. |
| 3   | Aktér | Pokračuje krokem 3 v Základním scénáři. |

**Alternativní scénář AS3 – Zobrazení Přihlášení – Neregistrovaný uživatel**

| Krok | Role | Akce |
| --- | --- | --- |
| 3c1 | Aktér | Klikne na odkaz „Already registered?” |
| 3c2 | Systém | Zobrazí obrazovku “Login”. |
| 3c3 | Aktér | Klikne na tlačítko „Register”. |
| 3c4 | Systém | Zobrazí obrazovku “Registration”. |
| 3   | Aktér | Pokračuje krokem 3 v Základním scénáři. |

**Alternativní scénář AS4 – Nevyplnění povinných údajů**

| Krok | Role | Akce |
| --- | --- | --- |
| 3d1 | Aktér | Nevyplní některý z povinných údajů a klikne na tlačítko “Register”. |
| 3d2 | Systém | Zvaliduje vyplněné údaje.  <br>Pro pole která nejsou vyplněná zobrazí pod daným polem následující chybové hlášky:  <br>\- Pro pole First Name: First Name is required.<br><br>\- Pro pole Last Name: Last Name is required.<br><br>\- Pro pole Email: Email is required.<br><br>\- Pro pole Phone: Phone number is invalid.<br><br>\- Pro pole Highest Education Level: Highest Education Level is required.  <br>\- Pro pole Nationality: Nationality is required.  <br>\- Pro pole Password: Password must contain at least 8 characters, including one uppercase letter, one lowercase letter, and one number.<br><br>Neregistruje uživatele a neuloží nic do databáze. |

**Alternativná scénář AS5 - Chybný formát telefonu**

| Krok | Role | Akce |
| --- | --- | --- |
| 3e1 | Aktér | Vyplní chybný formát telefonního čísla. |
| 3e2 | Systém | Zvaliduje vyplněné údaje (U telefonu kontruloje že jsou zadané pouze čísla, že pole není prázdné a že řetězec čísel má alespoň 9 čísel).  <br>Zobrazí chybovou hlášku: Phone number is invalid.  <br>Neregistruje uživatele a neuloží údaje do databáze. |

**Alternativná scénář AS6 - Chybný formát hesla**

| Krok | Role | Akce |
| --- | --- | --- |
| 3f1 | Aktér | Vyplní chybý formát hesla. |
| 3f2 | Systém | Zvaliduje vyplněné údaje (U hesla kontroluje, aby mělo alespoň 8 znaků, obsahovalo alespoň jedno velké písmeno, jedno malé písmeno a alespoň jedno číslo).  <br>Zobrazí chybovou hlášku: Password must contain at least 8 characters, including one uppercase letter, one lowercase letter, and one number. |

**Alternativní scénář AS7 – Duplikace emailů**

| Krok | Role | Akce |
| --- | --- | --- |
| 3g1 | Aktér | Vyplní správně všechny registrační údaje až na email. Do pole email vyplní email, který je již obsazený. |
| 3g2 | Systém | Zvalliduje vyplněné údaje.  <br>Zobrazí chybovou hlášku: The email has already been taken.  <br>Neregistruje uživatele a neuloží údaje do databáze. |

**Alternativní scénář AS8 – Chybný formát emailu**

| Krok | Role | Akce |
| --- | --- | --- |
| 3h1 | Aktér | Vyplní správně všechny registřační údaje až na email. Do pole email vyplní nevalidní formát. |
| 3h2 | Systém | Zvaliduje vyplněné údaje (U emailu kontoluje fomát : {alespoň jeden znak}@{alespoň jeden znak}.{alespoň jeden znak})  <br>Zobrazí chybovou hlášku: Email is invalid.  <br>Neregistruje uživatele a neuloží údaje do databáze. |

**Alternativní scénář AS9 – Neshodné potvrzení hesla**

| Krok | Role | Akce |
| --- | --- | --- |
| 3i1 | Aktér | Vyplní správně všechny registřační údaje až na Confirm Password. |
| 3i2 | Systém | Zvaliduje vyplněné údaje (U Confirm Password kontroluje, že je shodné s Password)  <br>Zobrazí chybovou hlášku: Passwords do not match.  <br>Neregistruje uživatele a neuloží údaje do databáze. |