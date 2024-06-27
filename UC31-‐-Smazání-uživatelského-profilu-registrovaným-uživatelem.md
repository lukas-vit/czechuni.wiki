**Název případu užití**

Smazání uživatelského profilu registrovaným uživatelem

**Identifikace případu užití**

UC31

**Identifikace obrazovek, které se vztahují k případu užití**

Profile - Account Information, Find your Education, Profile - Settings

**Cíl případu užití**

Umožnit aktérovi smazat a odstranit svůj profil.

**Primární aktér(ři)**

Registrovaný uživatel

**Pomocný aktér(ři)**

**Vstupní podmínky**

Aktér se nachází na obrazovce “Find your Education”.

**Výstupní podmínky**

Odstraněný uživatelský profil.

**Základní scénář**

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

**Alternativní scénář AS-1 - Nedstranění uživatelského profilu**

| Krok | Role | Akce |
| --- | --- | --- |
| 7a1 | Aktér | Stiskne tlačítko “CLOSE WINDOW” nebo "X". |
| 7a2 | Systém | Neprovede žádné změny. Zavře modální okno a zůstane na obrazovce "Profile - Settings". |