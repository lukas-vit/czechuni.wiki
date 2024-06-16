# CzechUni Plán 0. iterace

# Úvod

## Účel

_Účel tohoto dokumentu je získat přibližný plán 1. iterace pro doručení této iterace ve stanoveném termínu a požadovaném objemu._

## Rozsah

_Ze schválené verze tohoto dokumentu je třeba vycházet při přidělování a plánování jednotlivých úkonů_.

## Definice a zkratky

## Odkazy

## Historie verzí

| **Datum** | **Verze** | **Popis** | **Autor** |
| --- | --- | --- | --- |
| **12.3.2023** | 0.1 | Úvodní popis plánu iterace | Veverka |
| **13.5.2023** | 1.0 | Vyhodnocení plánu iterace | Veverka |
|     |     |     |     |

# Klíčové milníky

| Milník | Datum |
| --- | --- |
| Začátek iterace | 20.2.2023 |
| Začátek detailní analýzy | 20.3.2023 |
| Začátek implementace projektu | 27.3.2023 |
| Akceptace detailní analýzy | 17.4.2023 |
| Akceptace iterace | 15.5.2023 |
| Konec iterace | 15.5.2023 |

# Primární cíle

Cílem této iterace je vytvořit MVP aplikace pro CzechUni dle stanovených požadavků ze zadávací dokumentace doplněných o informace z interview se zadavatelem.

# Požadavky implementované v rámci této iterace

# Funkční požadavky

| ID požadavku | Název požadavku | Podrobný popis | Priorita<br><br>(1… nejvyšší priorita, 5…nejnižší priorita) | Odkaz na případ užití | Realizace |
| --- | --- | --- | --- | --- | --- |
| F001 | Přihlášení do aplikace | Actor - registrovaný nepřihlášený uživatel se přihlašuje do svého uživatelského účtu přes tlačítko Login pomocí uživatelského jména (e-mailové adresy) a hesla, poté je oprávněn provádět operace, které mu byly přiřazeny na základě jeho uživatelské role. | 1   | UC5 |
| F002 | Správa registrovaných uživatelů administrátorem | Actor - administrátor editovat a mazat uživatelské profily ostatních uživatelů (může upravit osobní informace a upravit přihlášky – jméno, příjmení, email, telefon, pas, národnost, pohlaví, místo a datum narození, nejvyšší dosažené vzdělání. | 1   | UC21 |
| F003 | Registrace uživatele z hlavní stránky | Actor - neregistrovaný uživatel může na hlavní stránce aplikace kliknutím na tlačítko “REGISTER” se zaregistrovat, v registračním formuláři vyplní všechna povinná pole: uživatelské jméno (e-mailová adresa), heslo, křestní jméno, příjmení, národnost, nejvyšší dosažené vzdělání. Po kliknutí na tlačítko zaregistrovat (“REGISTER”) je uživateli na jím uvedený e-mail zaslán odkaz, po kliknutí na tento odkaz uživatelem dojde k jeho autentizaci. | 1   | UC1 |
| F004 | Registrace uživatele z detailu studijního programu | Actor - neregistrovaný uživatel může na detailu studijního programu kliknout na odkaz “Login”, který ho přesměruje na přihlašovací obrazovku odkud se může překliknout na registraci (postup podobný jako je popsaný v požadavku F003). | 1   | UC2, UC1 |
| F005 | Informování o zpracování osobních údajů při registraci | Na konci registračního formuláře je pole s textem, které bude informovat, že kliknutím na tlačítko “REGISTER” uživatel bere na vědomí, že za účelem zpracování přihlášky budou jím poskytnuté osobní údaje zpracovány. | 1   | UC1, UC12 |
| F006 | Změna administrátorských osobních údajů | Actor - administrátor, správce studijních programů, správce vysoké školy, může kliknout v horní liště obrazovky na svůj profil a tlačítko správy profilu a editovat své osobní údaje, tj. First Name, Last Name, Email, Phone, Street, City, ZIP Code, County (jak u trvalé adresy, tak u kontaktní adresy) a heslo. | 1   | UC6 |
| F007 | Zrušení uživatelského účtu | Zrušení uživatelského účtu uživatele, Actor - registrovaný uživatel, kterému byl založen uživatelský účet, může svůj účet zrušit. Actor - administrátor může v rámci správy profilu smazat uživatelský účet registrovaného uživatele a správce studijních programů. | 1   | UC6 |
| F008 | Obnovení hesla | Actor - registrovaný uživatel může obnovit své heslo v případě jeho ztráty či z jiného důvodu. Po vyplnění své e-mailové adresy je prostřednictvím e-mailové adresy autentizován a může si nastavit nové heslo. | 1   | UC5 |
| F009 | Prohlížení katalogu studijních programů | Actor - registrovaný a přihlášený uživatel nebo neregistrovaný uživatel má možnost prohlížet na stránce “Programmes”, které může podle určitých atributů filtrovat. Těmito atributy pro filtrování jsou: Vysoká škola (University), typ programu (Degree Type), zaměření programu (Field of Study), začátek programu (Start Date), lokace (Location) a cena (Price), specializace (Specialization), forma studia (Form of study). Po kliknutí na tlačítko “SEARCH PROGRAMMES” se zobrazí upravený katalog podle filtru. | 1   | UC2 |
| F010 | Zobrazení obecně platných a specifických atributů studijního programu | Actor - nepřihlášený nebo neregistrovaný uživatel vybere jeden ze studijních programů a zobrazí se mu obecně platné atributy (Název studijního programu, vysoká škola, typ programu, forma studia, zaměření, délka studia v letech, jazyk studia, popis programu, požadavky pro přijetí, požadované přílohy a specifické atributy, nezobrazí se mu rozšířené informace (Extended Programme Information) - dlouhý popis studijního programu a seznamu předmětů). | 1   | UC3 |
| F011 | Zobrazení rozšířených informací o studijním programu | Actor - přihlášený uživatel vidí k obecně platným atributům i rozšířené údaje o studijním programu (Extended Programme Information - podrobný popis studijního programu a studované předměty). Pokud není actor - uživatel přihlášen, po přihlášení se mu rozšířené informace zobrazí. | 1   | UC3 |
| F012 | Editace údajů o uživateli v uživatelském profilu | Actor - registrovaný uživatel, který je přihlášen, může na svém profilu editovat údaje o své osobě: Křestní jméno, příjmení, email, telefon, číslo pasu, pohlaví, nejvyšší dosažené vzdělání, národnost, datum narození, místo narození, adresu trvalého bydliště, kontaktní adresu, předešlé studium. | 1   | UC6 |
| F013 | Založení přihlášky ke studijnímu programu | Actor - přihlášený uživatel může vybrat konkrétní studijní program a kliknutím na tlačítko „APPLY” založit přihlášku (Application) k vybranému studijnímu programu. | 1   | UC7 |
| F014 | Předvyplnění údajů o uživateli v založené přihlášce | Actor - systém vyplní z údajů o uživateli z uživatelského profilu přihlášeného registrovaného uživatele údaje v založené přihlášce. | 1   | UC7 |
| F015 | Editace údajů ve formuláři založené přihlášky ke studijnímu programu | Actor - přihlášený uživatel může editovat údaje na jím založené rozpracované přihlášce. | 1   | UC7 |
| F016 | Kontrola vyplnění údajů v založené přihlášce před pokračováním do dalšího kroku přihlášky | Actor - systém zkontroluje, že všechny povinné údaje o uživateli jsou vyplněny, nekontroluje věcnou správnost údajů. Údaje o uživateli jsou nastaveny jako povinné, tedy pokud nejsou všechny vyplněny, tak systém nepustí registrovaného uživatele do dalšího kroku procesu podávání přihlášky. Přihláška obsahuje povinná pole pro vyplnění adresy trvalého pobytu. | 1   | UC7 |
| F017 | Nabídka dalších služeb při zpracování přihlášky | Po vyplnění údajů o uživateli se registrovanému uživateli nabídnou další služby, které si volí pomocí checkboxů.<br><br>Zvolí-li checkbox “Do you need any other special services?“ – zobrazí se mu volné textové pole, kam může vepsat další požadavky. | 1   | UC7 |
| F018 | Nahrávání povinných příloh k rozpracované (založené) přihlášce | Actor - přihlášený uživatel může ke své založené přihlášce ke studijnímu programu nahrávat či mazat povinné přílohy. Formát těchto příloh má být standardní: jpeg, png, pdf, docx, pptx, xls. | 1   | UC7 |
| F019 | Kontrola nahrání povinných příloh k přihlášce | Actor - systém má před odchodem z nahrávání příloh zkontrolovat, zda byly povinné soubory nahrány. Systém nebude kontrolovat obsah. | 1   | UC7 |
| F020 | Kontrola formátu přílohy | Actor - systém má před akcí dokončení nahraní příloh zkontrolovat, zda jsou přílohy v povoleném formátu. | 1   | UC7 |
| F021 | Dokončení přihlášky ke studijnímu programu | Actor - přihlášený uživatel může prostřednictvím tlačítka dokončit a odeslat přihlášku (“SUBMIT”) dokončit přihlášku. Po jejím dokončení již přihlášku nelze v aplikaci měnit (ani nahrávat či mazat přílohy). | 1   | UC7 |
| F022 | Zaslání automatického e-mailu uživateli, který dokončil přihlášku | Actor - systém po dokončení přihlášky, tj. po stisknutí tlačítka dokončit a odeslat (“SUBMIT”) zašle e-mail s potvrzením o dokončení přihlášky a informací, že se s ním zadavatel e-mailově nebo telefonicky spojí. Zároveň bude v tomto e-mailu uvedena e-mailová adresa, prostřednictvím které se může registrovaný uživatel informovat o dalším postupu. | 1   | UC7 |
| F023 | Zaslání automatického e-mailu na e-mailovou adresu zadavatele o dokončení přihlášky | Actor - systém po dokončení přihlášky, tj. po stisknutí tlačítka dokončit a odeslat (“Submit Application”) zašle e-mail notifikaci na e-mailovou adresu [info@czechuni.cz](mailto:info@czechuni.cz) o žádosti o přihlášení do studijního programu. | 1   | UC7 |
| F024 | Průběžné ukládání formuláře založené přihlášky uživatelem | Actor - přihlášený uživatel může průběžně ukládat přihlášku prostřednictvím tlačítka “SAVE & EXIT” (uložit a opustit přihlášku). Toto tlačítko mu uloží přihlášku do uživatelského profilu a může se k ní vrátit a editovat ji až do jejího dokončení.<br><br>Kliknutím na tlačítko “CONTINUE” v procesu vyplňování založené přihlášky dojde k uložení vyplněných údajů a pokračování na dalším kroku přihlášky. | 1   | UC7 |
| F026 | Kontaktní formulář “Contact Us” | Actor - registrovaný uživatel, který je přihlášen může přes tlačítko “Contact Us” vyplnit kontaktní formulář, ve kterém ve volném poli “Question” specifikuje předmět svého dotazu, nápověda v textovém poli: „Write your question here...“<br><br>Actor - neregistrovaný uživatel je po kliknutí na tlačítko “Contact Us” naveden na formulář, ve kterém vyplní registrační údaje: jméno, příjmení, telefon, mail (First name, Last name, Email, Phone) a samotnou otázku.<br><br>V případě, že se chce neregistrovaný uživatel současně s otázkou i registrovat, tak může zaškrtnout check-box “I want to register” a vyplnit své nejvyšší dosažené vzdělání. Národnost, heslo a potvrzení hesla (Highest Education Level, Nationality, Password, Confirm Password). Pro postup dále uvedený není samotná registrace neregistrovaného uživatele podmínkou. Po vyplnění kontaktního formuláře a jeho uzavření přes tlačítko “SEND” aplikace zasílá na e-mailovou adresu [info@czechuni.cz](mailto:info@czechuni.cz) e-mail s vyplněnými poli kontaktního formuláře. Tlačítko “Contact Us” je umístěno u každého studijního programu a je též umístěno v horní a dolní liště. Jeho funkcionalita je vždy stejná. | 1   | UC8 |

# Problémové body

| Problém | Stav (evidován/v řešení/vyřešen) | Poznámky |
| --- | --- | --- |
|     |     |     |

# Závěrečné zhodnocení iterace

| Předmět hodnocení | Iterace nebo její část |
| --- | --- |
| Datum hodnocení | 13.05.2023 |
| Účastníci iterace | Tým |
| Stav projektu | Podle plánu |

## Hodnocení dosažení cílů

Cíle byly splněny. Veškeré požadavky nejvyšší priority byly vyřešeny. Zároveň i některé z požadavků priorit nižších jsme vyřešili také.

## Pracovní položky: Plánované vs. Dokončené

Veškeré položky v rámci iterace byly splněny včas.