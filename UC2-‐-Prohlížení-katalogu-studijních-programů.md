**Název případu užití**

Prohlížení katalogu studijních programů

**Identifikace případu užití**

UC2

**Identifikace obrazovek, které se vztahují k případu užití**

Find your education, Programmes

**Cíl případu užití**

Cílem je umožnit uživateli prohlížet si katalog studijních programů.

**Primární aktér(ři)**

Neregistrovaný uživatel, Registrovaný uživatel, Správce vysoké školy, Správce studijních programů, Administrátor

**Pomocný aktér(ři)**

**Vstupní podmínky**

Uživatel se nachází na webových stránkách CzechUni na obrazovce “Find your Education”.

**Výstupní podmínky**

Uživatel má zobrazený katalog studijních programů.

**Základní scénář**

| Krok | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Stiskne tlačítko “FIND YOUR PROGRAMME” nebo položku menu v horní liště “Programmes” v horní liště nebo tlačítko "VIEW ALL STUDY PROGRAMMES" v sekci Programmes.|
| 2   | Systém | Zobrazí obrazovku “Programmes”, na které zobrazí všechny aktivní studijní programy. |
| 3   | Aktér | Prohlíží si zobrazené aktivní studijní programy. |

**Alternativní scénář AS1 – Vstup z jiné obrazovky**

| Krok | Role | Akce |
| --- | --- | --- |
| 1a1 | Aktér | Nachází se na jiné obrazovce, než je "Programme catalogue”. |
| 1a2 | Aktér | Klikne položku na “Programmes” v menu v horní liště . |
| 2   | Systém | Pokračuje krokem 3 v Základním scénáři. |

**Alternativní scénář AS2 – Filtrování studijních programů**

| Krok | Role | Akce |
| --- | --- | --- |
| 2b1 | Aktér | Na obrazovce “Programmes”Vybere hodnotu/hodnoty z jednoho nebo více dropdown filtračních údajů<br><br>Údaje, podle kterých lze filtrovat: Field of Study, University, Degree Type, Programme Start, Location, Price, Study Branch, Form of Study |
| 2b2 | Aktér | Stiskne tlačítko “SEARCH PROGRAMMES”. |
| 2b3 | Systém | Zobrazí vyfiltrovaný katalog studijních programů. |
| 3   | Aktér | Prohlíží si zobrazené aktivní studijní programy. |