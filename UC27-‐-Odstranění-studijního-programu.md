**Název případu užití**

Odstranění studijního programu

**Identifikace případu užití**

UC27

**Identifikace obrazovek, které se vztahují k případu užití**

Administration, Administration – Study Programmes

**Cíl případu užití**

Umožnit aktérovi odstranit studijní program.

**Primární aktér(ři)**

Administrátor, Správce studijních programů, Správce vysoké školy

**Pomocný aktér(ři)**

**Vstupní podmínky**

Aktér se nachází na jakékoliv obrazovce v administrátorské sekci Administration.

**Výstupní podmínky**

Odstraněný studijní program.

**Základní scénář – Odstranění studijního programu**

| Krok | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Klikne na tlačítko “Programmes” v levém menu. |
| 2   | Systém | Zobrazí obrazovku “Administration – Study Programmes”, kde je seznam studijních programů, které má daný uživatel na starost s možnostmi “EDIT”, “CLONE, “DISABLE”,”DELETE.” |
| 3   | Aktér | Klikne na tlačítko “DELETE” u studijního programu, který chce odstranit. |
| 4   | Systém | Zobrazí modální okno s potvrzením o odstranění.  <br>Zobrazí:  <br>Nadpis - Delete confirmation<br><br>Text - Are you sure you want to delete this item?<br><br>Tlačítka - CLOSE WINDOW, DELETE, X |
| 5   | Aktér | Stiskne tlačítko “DELETE”. |
| 6   | Systém | Uloží možnost uživatele, odstraní studijní program a vymaže o něm záznam z databáze.  <br>Zobrazí stránku “Administration – Study Programmes”, kde se daný studijní program již nezobrazuje. |

**Alternativní scénář AS1 – Opuštění odstranění studijního programu**

| Krok | Role | Akce |
| --- | --- | --- |
| 5a1 | Aktér | Stiskne tlačítko "CLOSE WINDOW” nebo “X”. |
| 5a2 | Systém | Neprovede žádné změny.  <br>Zobrazí stránku “Administration – Study Programmes” |