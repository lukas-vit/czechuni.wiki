**Název případu užití**

Přihlášení do aplikace

**Identifikace případu užití**

UC5

**Identifikace obrazovek, které se vztahují k případu užití**

Horní lišta každé obrazovky, Login, Registration, Password Reset

**Cíl případu užití**

Umožnit uživateli, který je registrovaný, přihlásit se do aplikace, aby mohl využívat všechny funkcionality, které aplikace nabízí.

**Primární aktér(ři)**

Registrovaný uživatel, Administrátor, Správce vysoké školy, Správce studijních programů, Administrátor

**Pomocný aktér(ři)**

**Vstupní podmínky**

Registrovaný uživatel, který není přihlášený se nachází na webových stránkách CzechUni.

**Výstupní podmínky**

Registrovaný uživatel je úspěšně přihlášen.

**Základní scénář**

| Krok | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Klikne na tlačítko “Login” v horní liště obrazovky. |
| 2   | Systém | Zobrazí obrazovku “Login”. |
| 3   | Aktér | Vyplní pole Email a Password validními údaji. |
| 4   | Aktér | Klikne na tlačítko “Login”. |
| 5   | Systém | Zvaliduje vyplněné údaje. |
| 6   | Systém | Přihlásí uživatele, přesune uživatele na obrazovku “Find your Education” a zobrazí hlášku o úspěšném přihlášení. |

**Alternativní scénář AS1 – Vyplnění nevalidních údajů**

| Krok | Role | Akce |
| --- | --- | --- |
| 3a1 | Aktér | Vyplní pole Email a Password nevalidními údaji. |
| 3a2 | Aktér | Klikne na tlačítko “Login”. |
| 3a3 | Systém | Zvaliduje vyplněné údaje. |
| 3a4 | Systém | Zobrazí pod poli k vyplnění chybovou hlášku: “These credentials do not match our records.” |

**Alternativní scénář AS2 - Přihlášení z registračního formuláře**

| Krok | Role | Akce |
| --- | --- | --- |
| 2b1 | Aktér | Klikne na odkaz “Register here”. |
| 2b2 | Systém | Zobrazí obrazovku “Registration”. |
| 2b3 | Aktér | Klikne na odkaz „Already registered”. |
| 2   |     | Scénář pokračuje krokem 2 základního scénáře |

**Alternativní scénář AS3 - Zapomenuté heslo**

| Kroky | Role | Akce |
| --- | --- | --- |
| 3c1 | Aktér | Klikne na odkaz “Forgot yout password?” |
| 3c2 | Systém | Zobrazí obrazovku “Password reset”. |
| 3c3 | Aktér | Vyplní svůj registrační email. |
| 3c4 | Systém | Zašle email s odkazem na vytvoření nového hesla. |
| 3c5 | Aktér | Vyplní nové heslo a potvrzení nového hesla a stiskne Reset Password |
| 3c6 | Systém | Systém uloží nové heslo. |
| 3c7 | Systém | Přesune uživatele na obrazovku “Find your Education”. |