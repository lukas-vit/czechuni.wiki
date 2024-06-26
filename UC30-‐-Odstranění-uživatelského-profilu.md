**Název případu užití**

Odstranění uživatelského profilu

**Identifikace případu užití**

UC30

**Identifikace obrazovek, které se vztahují k případu užití**

Administration, Administration – Clients, Administration – Users

**Cíl případu užití**

Umožnit administrátorovi odstranit uživatelský profil, profil správce studijních programů nebo profil správce vysoké školy nebo profil jiného administrátora.

**Primární aktér(ři)**

Administrátor

**Pomocný aktér(ři)**

**Vstupní podmínky**

Aktér se nachází na jakékoliv obrazovce v administrátorské sekci Administration.

**Výstupní podmínky**

Odstraněný profil uživatele.

**Základní scénář – Odstranění uživatelského profilu**

| Krok | Role | Akce |
| --- | --- | --- |
| 1   | Aktér | Klikne na tlačítko "Clients” v levém menu. |
| 2   | Systém | Zobrazí obrazovku “Administration – Clients”, kde je seznam všech uživatelů typu “registrovaný uživatel”. |
| 3   | Aktér | Klikne na tlačítko “DELETE” u profilu, který chce odstranit. |
| 4   | Systém | Zobrazí modální okno s potvrzením o odstranění.  <br>Zobrazí:  <br>Nadpis - Delete confirmation<br><br>Text - Are you sure you want to delete this item?<br><br>Tlačítka - CLOSE WINDOW, DELETE, X |
| 5   | Aktér | Stiskne tlačítko “DELETE”. |
| 6   | Systém | Odstraní uživatelský profil z aplikace a databáze.  <br>Zobrazí obrazovku “Administration – Clients”, kde již není odstranění profil.<br><br>Zobrazí hlášku o úspěšném provedení operace: Client deleted successfully |

**Aleternativní scénář AS1 – Neodstranění uživatelského profilu**

| Krok | Role | Akce |
| --- | --- | --- |
| 5a1 | Aktér | Stiskne tlačítko “CLOSE WONDOW” nebo “X”. |
| 5a2 | Systém | Neprovede žádné změny.  <br>Zobrazí obrazovku “Administration – Clients”, na které nedošlo k žádné změně. |

**Alternativní scénář AS2 – Odstranění profilu správce vysoké školy nebo správce studijních programů nebo administrátor**

| Krok | Role | Akce |
| --- | --- | --- |
| 1b1 | Aktér | Klikne na tlačítko "Users” v levém menu. |
| 1b2 | Systém | Zobrazí obrazovku “Administration – Users”, kde je seznam všech uživatelů typu “správce vysoké školy”, “správce studijních programů” a “administrátor”. |
| 1b3 | Aktér | Klikne na tlačítko “DELETE” u profilu, který chce odstranit. |
| 1b4 | Systém | Zobrazí modální okno s potvrzením o odstranění.  <br>Zobrazí:  <br>Nadpis - Delete confirmation<br><br>Text - Are you sure you want to delete this item?<br><br>Tlačítka - CLOSE WINDOW, DELETE, X |
| 1b5 | Aktér | Stiskne tlačítko “DELETE”. |
| 1b6 | Systém | Odstraní profil z aplikace a databáze.  <br>Zobrazí obrazovku “Administration – Users”, kde již není odstranění profil.<br><br>Zobrazí hlášku o úspěšném provedení operace: User deleted successfully |

**Alternativní scénář AS3 – Neodstranění profilu správce vysoké školy nebo správce studijních programů nebo administrátor**

| Krok | Role | Akce |
| --- | --- | --- |
| 1c1 | Aktér | Klikne na tlačítko "Users” |
| 1c2 | Systém | Zobrazí obrazovku “Administration – Users”, kde je seznam všech uživatelů typu “správce vysoké školy”, “správce studijních programů” a “administrátor”. |
| 1c3 | Aktér | Klikne na tlačítko “DELETE” u profilu, který chce odstranit |
| 1c4 | Systém | Zobrazí modální okno s potvrzením o odstranění.  <br>Zobrazí:  <br>Nadpis - Delete confirmation<br><br>Text - Are you sure you want to delete this item?<br><br>Tlačítka - CLOSE WINDOW, DELETE, X |
| 1c5 | Aktér | Stiskne tlačítko “CLOSE WINDOW” nebo “X”. |
| 1c6 | Systém | Neprovede žádné změny.  <br>Zobrazí obrazovku “Administration – Users”, na které nedošlo k žádné změně. |