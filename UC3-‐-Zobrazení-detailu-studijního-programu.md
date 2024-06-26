**Název případu užití**

Zobrazení detailu studijního programu

**Identifikace případu užití**

UC3

**Identifikace obrazovek, které se vztahují k případu užití**

Programmes, Programme, University Profile

**Cíl případu užití**

Cílem je umožnit uživateli zobrazit detail studijního programu.

**Primární aktér(ři)**

Nepřihlášený uživatel, Přihlášený uživatel, Správce vysoké školy, Správce studijních programů, Administrátor

**Pomocný aktér(ři)**

**Vstupní podmínky**

Uživatel se nachází na obrazovce “Programmes”.

**Výstupní podmínky**

Zobrazený detail studijního programu.

**Základní scénář – Nepřihlášený uživatel**

| Krok | Role | Akce |
| --- | --- | --- |
| 1   | Nepřihlášený uživatel | Klikne na studijní program, který ho zaujal. |
| 2   | Systém | Zobrazí obrazovku “Programme”  <br>Zobrazí: Specifické atributy programu, Obecně platné atributy programu, Krátký popis programu a popis univerzity s odkazem na profil univerzity, Sekce Předměty (která je prázdná)<br><br>U krátkého popisu programu zobrazí informační hlášku s odkazem na přihlášení: You have to be logged in to see the full programme info. Click here to login  <br>U sekce Předměty zobrazí hlášku s odkazem na přihlášení: You have to be logged in to see the full subjects. Click here to login |

**Základní scénář – Přihlášený uživatel, Správce vysoké školy, Správce studijních programů, Administrátor**

| Krok | Role | Akce |
| --- | --- | --- |
| 1   | Přihlášený uživatel | Klikne na studijní program, který ho zaujal. |
| 2   | Systém | Zobrazí obrazovku Programme.<br><br>Zobrazí: Specifické atributy programu, Obecně platné atributy programu, Rozšířené informace o programu, Podrobný popis programu, Seznam předmětů, Popis univerzity s odkazem na profil univerzity |

**Alternativní scénář AS1 – Vstup ze stránky University Profile**

| Krok | Role | Akce |
| --- | --- | --- |
| 1a1 | Aktér | Klikne na studijní program, který ho zaujal. |
| 1a2 | Systém | Zobrazí obrazovku "Programme". |

**Alternativní scénář AS2 – Vstup ze stránky Find your Education (sekce Newly Added Programmes)**

| Krok | Role | Akce |
| --- | --- | --- |
| 1b1 | Aktér | Klikne na studijní program, který ho zaujal. |
| 1b2 | Systém | Zobrazí obrazovku "Programme". |