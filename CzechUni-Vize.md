CzechUni

Vize

# Úvod

## Účel

Účelem tohoto dokumentu je zachytit základní strategii, kontext a souvislosti v rámci vývoje software aplikace.

## Rozsah

Rozsah tohoto souboru je pouze v rámci tohoto projektu.

## Definice a zkratky

CzechUni je webový aplikace pro zahraniční studenty, kteří chtějí studovat v České republice vysokoškolské studijní programy v cizích jazycích.

## Odkazy

[CzechUni - Slovník pojmů.docx](https://vse.sharepoint.com/sites/CzechUnidiplomky/_layouts/15/Doc.aspx?sourcedoc=%7B923F0730-46DE-45F6-A520-CBDFAFF53DD1%7D&file=CzechUni%20-%20Slovni%CC%81k%20pojmu%CC%8A.docx&action=default&mobileredirect=true&DefaultItemOpen=1)  
[Zadání_projektu](https://vse.sharepoint.com/:b:/s/CzechUnidiplomky/EQ7LcrsYtFpEjZfS4biqt9gBWfnKCAMhbajOUV4_BeggSw?e=JGyWDh)

## Historie verzí

| **Datum** | **Verze** | **Popis** | **Autor** |
| --- | --- | --- | --- |
| **20.2.2023** | 1   | Prvotní hrubé plnění dokumentu | Š. Sajner, R. Patočka |
| **14.3.2023** | 2   | Aktualizace dokumentu vzhledem ke slovníku projektu a k požadavkům. | Š. Sajner, R. Patočka |
| **27.10.2023** | 3   | Aktualizace vize vzhledem k zadáním diplomových prací | &nbsp;Š. Sajner, L. Vít |
| **2.11.2023** | 4   | Aktualizace vize vzhledem ke slovníku a interview se zadavatelem | Š. Sajner, L. Vít |

# Vymezení vize

## Vymezení problému

| **Definice problému** | Společnost Czech Education potřebuje vyvinout software pro zahraniční studenty, kteří mají zájem studovat studijní program na vysoké škole v České republice. |
| --- | --- |
| **Koho problém ovlivňuje** | Czech Education, zájemce o studium, vysoké školy |
| **Dopady problému** | Obtížná správa žádostí a poskytování služeb zájemcům o studium v ČR.<br><br>Nepřehledné hledání vhodných vysokoškolských studijních programů |
| **Přínosy úspěšného řešení problému** | Zjednodušené poskytování informací o studijních programech zájemcům ze zahraničí, zjednodušené přihlašování zahraničních studentů do studijních programů, online přístup do aplikace |

## Vymezení produktu

| **Název vyvíjeného IS/ICT** | CzechUni |
| --- | --- |
| **Pro** | Zaměstnance Czech Education, zahraniční zájemce o studium na vysoké škole v České republice a pro univerzity, které chtějí v aplikaci CzechUni zobrazovat a spravovat své studijní programy. |
| **Který** | Umožní zobrazení katalogu cizojazyčných studijních programů, zobrazení informací o studijních programech a o univerzitách, vyplňování a podávání přihlášek na konkrétní studijní program, zobrazení dodatečných informací o studijních programech a nabízení dalších služeb Czech Education zájemcům o studium.<br><br>Aplikace dále umožňuje přidávat a spravovat studijní programy a profily univerzit, uživatelské účty, přihlášky a dodatečné služby. |

# Popis všech zúčastěných subjektů

## Seznam subjektů

| **Název** | **Popis** | **Odpovědnost** |
| --- | --- | --- |
| Czech Education | Společnost, pro kterou je software vyvíjen, zadavatel projektu | Zadání projektu, akceptace požadavků, akceptace výsledného produktu, investor projektu |
| Unregistered user (Guest, neregistrovaný uživatel) | Host na stránce, který si prohlíží vysokoškolské programy nebo školy | Prohlížení katalogu studijních programů, prohlížení informací o vysokých školách, zobrazování informací o konkrétních programech |
| Registered user (registrovaný uživatel) | Zájemce o vysokoškolský program, který chce znát detailní a individuální informace o programu a který se může přihlašovat na vysokoškolský program | Poskytování kontaktních a registračních údajů, vyplnění a podání přihlášky na studijní program |
| Administrator<br><br>(Administrátor) | Správce celé aplikace | Správa, přidávání a mazání studijní programy a profily univerzit, správa a mazání uživatelských účtů, správa přihlášek a dodatečné služby |
| Program administrator<br><br>(Správce studijních programů) | Správce studijních programů a vysokých škol | Správa přidávávání a mazání studijních programů a profilů vysokých škol. |
| University administrator<br><br>(Správce vysoké školy) | Správce jedné vysoké školy a jejích studijních programů | Správa informací o své vysoké škole, správa informací o studijních programech své vysoké školy. |
| Zahraniční studenti | Studenti ze zahraničí, kteří chtějí studovat na vysoké škole v České republice | Studium na české vysoké škole. |
| Vysoké školy | Vzdělávací instituce v České republice | Zajištění studia pro studenty. |
| Správce služeb Czech Education | Interní správce služeb pro zahraniční studenti jako odvezení z letiště či jazykové kurzy | Pomoc zahraničním studentům s životem v České republice se zaměřením na studium na vysoké škole. |
| Technický tým | Tým analytiků, vývojářů, testerů, UX designéra a projektového manažera | Analýza, návrh, vývoj a otestování webové aplikace, řízení projektu dodávky produktu. |
| Technická podpora | Údržba aplikace | Změna statických textů, oprava chyb a technická podpora.. |

## Uživatelské rozhraní

Ze strany hlavních uživatelů, tedy zájemců o studium v České republice se jedná o katalog, který zobrazuje studijní programy, které lze studovat v angličtině. V katalogu má uživatel možnost zobrazit si detail programu, zažádat o zaslání dodatečných informací o programu anebo vyplnit a podat přihlášku na konkrétní program (je-li registrovaný). Dále může uživatel přes kontaktní formulář zažádat o pomoc nebo editovat své údaje ve svém profilu, je-li v aplikaci zaregistrován a přihlášen.

Aplikace musí být responzivní, celé rozhraní musí být použitelné na počítači, tabletu i telefonu a musí být uživatelsky přívětivé, aby neměl žádný uživatel problém se v aplikaci orientovat a mohl ji bez problému používat.

Aplikaci bude také používat správce studijních programů, který spravuje katalog studijních programů a profily vysokých škol. Bude mu zpřístupněno uživatelské rozhraní pro administraci, kde bude moci studijní programy a profily vysokých škol spravovat. Další rolí je správce vysoké školy, kterému bude zpřístupněno rozhraní „Správa“, která umožní uživateli spravovat informace o své vysoké škole a informace o studijních programech své vysoké školy. Posledním typem uživatele je administrátor, který může spravovat studijní programy stejně jako správce studijních programů a může také editovat údaje na profilu uživatele a mazat jejich účty, tudíž je potřeba aby i funkcionalita editace profilu byla snadno proveditelná a přívětivá.

Uživatelské rozhraní budou užívat desítky až stovky uživatelů, kterými budou zejména zahraniční studenti. Aplikace bude možnost používat v anglickém a čínském jazyce. Nejvíce uživatelů očekáváme v termínech přihlášek na vysokou školu.

# Přehled produktu

## Požadavky a funkce

| **Požadavek (potřeba)** | **Priorita\*** | **Podrobný popis** | **Plánované spuštění** |
| --- | --- | --- | --- |
| Online přístup | 1   | Přístup přes webové rozhraní na telefonu, počítači, tabletu z geograficky odlišných míst | Realizováno v rámci prototypu |
| Prohlížení katalogu studijních programů | 1   | Základní funkcionalita, každý host webové aplikace si může prohlížet katalog studijních programů, který si může i filtrovat | Realizováno v rámci prototypu |
| Zobrazení detailu vybraného studijního programu | 1   | Zobrazení všech relevantních informací o programu – název, název vysoké školy, typ studia… | Realizováno v rámci prototypu |
| Registrace do aplikace | 1   | Vážný zájemce o studium si může vytvořit účet, díky kterému se následně může přihlašovat do studijních programů | Realizováno v rámci prototypu |
| Přihlašování na studijní programy | 1   | Přihlášený uživatel může podat přihlášku na studijní program, o který má zájem | Realizováno v rámci prototypu |
| Správa registrovaných uživatelů | 1   | Zobrazení, správa a mazání účtu registrovaných uživatelů, nahlížení do údajů přes administrátorský účet |     |
| Správa studijních programů | 1   | Přidávání, aktualizace, editace a mazání studijních programů přes účet správce studijních programů, přes administrátorský účet a přes účet správce vysoké školy. |     |
| Správa profilu vysoké školy | 1   | Přidání, správa a zneaktivnění profilů vysokých škol. Správa přes účet správce studijních programů a přes účet správce vysoké školy a přes účet administrátorský. Zneaktivnění pouze přes administrátorský účet. |     |
| Správa dokončených přihlášek | 1   | Možnost upravovat a dokončené přihlášky administrátorem. |     |
| Zobrazení a upravení viditelnosti národností pro uživatele | 2   | Administrátor může rozhodnout o tom, které národnosti se uživateli zobrazí |     |
| Zobrazení a upravení viditelnosti jazyků pro studijní programy pro uživatele | 2   | Admninistrátor může rozhodnout o tom, které jazyky studijního programu se uživateli zobrazí. |     |
| Správa povinných příloh pro studijní programy | 2   | Správa příloh, které jsou potřeba pro přihlášení na vysokou školu. (maturitní vysvědčení atd.). Správa typu souboru, popisu a formátu. |     |
| Správa pomocných služeb poskytovaných v rámci přihlášky | 2   | Úprava a mazání nabízených služeb, o které má uživatel možnost žádat při přihlašování na školu. |     |
| Správa kategorií studijních programů | 2   | Správa kategorií a přiřazení studijních programů pod jednotlivé kategorie |     |
| Lokalizace do čínštiny | 1   | Zobrazení UI aplikace v jazyce čínština. Jedná se pouze o statické stránky. |     |
| Kategorizace studijních programů | 1   | Zobrazení kategorií studijních programů. |     |
| Rozšíření filtrování studijních programů | 2   | Filtrování studijních programů a vyhledávání mezi studijními programy. |     |
| Zobrazení a správa profilu správce vysokých škol | 3   | Zobrazení informací o správci vysoké školy a správa jeho informací. |     |
| Zobrazení katalogu vysokých škol | 1   | Zobrazení seznamu vysokých škol. |     |
| Stránka o životě v česku | 3   | Zobrazení informací o životě v česku a na českých univerzitách. |     |
| Stránka „O nás“ | 3   | Zobrazení informací o firmě Czech Education. |     |
| Detail vysoké školy | 1   | Actor - uživatel musí mít možnost zobrazit si detail vysoké školy, který bude obsahovat fotku vysoké školy, popis školy, kontaktní údaje, mapu a první 4 studijní programy s možností zobrazit více. |     |

**Diskuze:**

| Import dat o studijních programech | 1   | Přidání nových anglických studijních programů českých univerzit |
| --- | --- | --- |