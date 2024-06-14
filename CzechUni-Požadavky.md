# Požadavky CzechUni

# Požadavky Prototyp (0. iterace)
[CzechUni_-_Požadavky.docx](uploads/dd0a5d5541e1a68ef6bcdc9d704024d2/CzechUni_-_Požadavky.docx)

# Požadavky CzechUni (1-7. iterace)
# Úvod

## Účel

Účelem tohoto dokumentu je vymezit funkční a nefunkční požadavky na webovou aplikaci pro zahraniční studenty – CzechUni, a to na základě zadání od zadavatele.

## Rozsah

Rozsah tohoto dokumentu je v pouze v rámci projektu vývoje webové aplikace CzechUni..

## Definice a zkratky

[CzechUni - Slovník pojmů.docx](https://vse.sharepoint.com/sites/CzechUnidiplomky/_layouts/15/Doc.aspx?sourcedoc=%7B923F0730-46DE-45F6-A520-CBDFAFF53DD1%7D&file=CzechUni%20-%20Slovni%CC%81k%20pojmu%CC%8A.docx&action=default&mobileredirect=true)

## Odkazy

[Zadání projektu](https://vse.sharepoint.com/:b:/s/teams-22742/EdOfmvfK6kBBtgd_fUihUZsBLvY4XavYHgTzKVHWEn97iw?e=NviR60)[CzechUni - Vize.docx](https://vse.sharepoint.com/:w:/r/sites/CzechUnidiplomky/_layouts/15/Doc.aspx?sourcedoc=%7B6249BEF9-797F-4846-9518-C596A6D8BE4B%7D&file=CzechUni%20-%20Vize.docx&action=default&mobileredirect=true)

## Historie verzí

| **Datum** | **Verze** | **Popis** | **Autor** |
| --- | --- | --- | --- |
| **6.3.2023** | 0.1 | První návrh požadavků po interview se zadavatelem | Š. Sajner, R. Patočka |
| **8.3.2023** | 0.2 | Revize požadavků po schváleném interview se zadavatelem | Š. Sajner, R. Patočka |
| **12.3.2023** | 0.3 | Revize požadavků po jednání s vedoucím projektu a architektem | Š. Sajner, R. Patočka |
| **14.3.2023** | 0.4 | Revize požadavků po jednání se všemi řešiteli projektu dne 13.3.2023 | Š. Sajner, R. Patočka |
| **22.3.2023** | 0.5 | Revize požadavků po jednání s řešiteli projektu dne 20.3.2023 | Š. Sajner, R. Patočka |
| **27\. 3. 2023** | 1.0 | Revize požadavků na základě odpovědí na dodatečné dotazy na zástupce zadavatele | Š. Sajner, R. Patočka |
| **1.4.2023** | 1.1 | Revize požadavků na základě detailní analýzy use case | Š. Sajner, R. Patočka |
| **10.4.2023** | 1.2 | Revize požadavků na základě detailní analýzy use case | Š. Sajner, R. Patočka |
| **17.4.2023** | 1.3 | Finální úprava před schválením | Š. Sajner, R. Patočka |
| **13.5.2023** | 2.0 | Úprava detailní analýzy po schválení | Š. Sajner, R. Patočka |
| **27.10.2023** | 3.0 | Přidání požadavků pro schválení zadavatelem | Š. Sajner, L. Vít |
| **2.11.2023** | 3.1 | Aktualizace požadavků | Š. Sajner, L. Vít |
| **6.11.2023** | 3.2 | Aktualizace požadavků na základě dokumentu Vize | Š. Sajner, L. Vít |
| **8.11.2023** | 3.3 | Diskuze nad přidanými požadavky | Š. Sajner, L. Ví |
| **9.11.2023** | 3.4 | Úprava požadavků | Š. Sajner |
| **10.11.2023** | 3.5 | Úprava požadavků | Š. Sajner |
| **13.11.2023** | 3.6 | Finalizace požadavků k zaslání na schválení zadavatelem | Š. Sajner |
| **15.11.2023** | 3.7 | Lokalizace Use casů na požadavky | Š. Sajner |
| **26.11.2023** | 3.8 | Aktualizace požadavků podle komunikace se zadavatelem- | Š. Sajner |
| **26.11.** | 3.9 | Aktualizace pojmů, oprava chyb | Š. Sajner |

# Funkční požadavky

| ID požadavku | Název požadavku | Podrobný popis | Priorita<br><br>(1… nejvyšší priorita, 5…nejnižší priorita) | Odkaz na případ užití | Realizace |
| --- | --- | --- | --- | --- | --- |
| F001 | Přihlášení do aplikace | Actor - registrovaný nepřihlášený uživatel se přihlašuje do svého uživatelského účtu přes tlačítko Login pomocí uživatelského jména (e-mailové adresy) a hesla, poté je oprávněn provádět operace, které mu byly přiřazeny na základě jeho uživatelské role. | 1   | UC5 | Realizováno v rámci prototypu |
| F002 | Správa registrovaných uživatelů administrátorem | Actor - administrátor editovat a mazat uživatelské profily ostatních uživatelů (může upravit osobní informace a upravit přihlášky – jméno, příjmení, email, telefon, pas, národnost, pohlaví, místo a datum narození, nejvyšší dosažené vzdělání. | 1   | UC21 | Realizováno v rámci prototypu |
| F003 | Registrace uživatele z hlavní stránky | Actor - neregistrovaný uživatel může na hlavní stránce aplikace kliknutím na tlačítko “REGISTER” se zaregistrovat, v registračním formuláři vyplní všechna povinná pole: uživatelské jméno (e-mailová adresa), heslo, křestní jméno, příjmení, národnost, nejvyšší dosažené vzdělání. Po kliknutí na tlačítko zaregistrovat (“REGISTER”) je uživateli na jím uvedený e-mail zaslán odkaz, po kliknutí na tento odkaz uživatelem dojde k jeho autentizaci. | 1   | UC1 | Realizováno v rámci prototypu |
| F004 | Registrace uživatele z detailu studijního programu | Actor - neregistrovaný uživatel může na detailu studijního programu kliknout na odkaz “Login”, který ho přesměruje na přihlašovací obrazovku odkud se může překliknout na registraci (postup podobný jako je popsaný v požadavku F003). | 1   | UC2, UC1 | Realizováno v rámci prototypu |
| F005 | Informování o zpracování osobních údajů při registraci | Na konci registračního formuláře je pole s textem, které bude informovat, že kliknutím na tlačítko “REGISTER” uživatel bere na vědomí, že za účelem zpracování přihlášky budou jím poskytnuté osobní údaje zpracovány. | 1   | UC1, UC12 | Realizováno v rámci prototypu |
| F006 | Změna registračních údajů | Actor - přihlášený uživatel, může kliknout v horní liště obrazovky na svůj profil a tlačítko správy profilu a editovat všechny své registrační údaje, tj. uživatelské jméno (e-mailová adresa),<br><br>křestní jméno, příjmení, národnost, nejvyšší dosažené vzdělání, telefon, heslo. | 1   | UC6 | Realizováno v rámci prototypu |
| F007 | Zrušení uživatelského účtu | Zrušení uživatelského účtu uživatele, Actor - registrovaný uživatel, kterému byl založen uživatelský účet, může svůj účet zrušit. Actor - administrátor může v rámci správy profilu smazat uživatelský účet registrovaného uživatele a správce studijních programů. | 1   | UC6 | Realizováno v rámci prototypu |
| F008 | Obnovení hesla | Actor - registrovaný uživatel může obnovit své heslo v případě jeho ztráty či z jiného důvodu. Po vyplnění své e-mailové adresy je prostřednictvím e-mailové adresy autentizován a může si nastavit nové heslo. | 1   | UC6 | Realizováno v rámci prototypu |
| F009 | Prohlížení katalogu studijních programů | Actor - registrovaný a přihlášený uživatel nebo neregistrovaný uživatel má možnost prohlížet na stránce “Programmes”, které může podle určitých atributů filtrovat. Těmito atributy pro filtrování jsou: Vysoká škola (University), typ programu (Degree Type), zaměření programu (Field of Study), začátek programu (Start Date), lokace (Location) a cena (Price), specializace (Specialization), forma studia (Form of study). Po kliknutí na tlačítko “SEARCH PROGRAMMES” se zobrazí upravený katalog podle filtru. | 1   | UC2 | Realizováno v rámci prototypu |
| F010 | Zobrazení obecně platných a specifických atributů studijního programu | Actor - nepřihlášený nebo neregistrovaný uživatel vybere jeden ze studijních programů a zobrazí se mu obecně platné atributy (Název studijního programu, vysoká škola, typ programu, forma studia, zaměření, délka studia v letech, jazyk studia, popis programu, požadavky pro přijetí, požadované přílohy a specifické atributy, nezobrazí se mu rozšířené informace (Extended Programme Information) - dlouhý popis studijního programu a seznamu předmětů). | 1   | UC3 | Realizováno v rámci prototypu |
| F011 | Zobrazení rozšířených informací o studijním programu | Actor - přihlášený uživatel vidí k obecně platným atributům i rozšířené údaje o studijním programu (Extended Programme Information - podrobný popis studijního programu a studované předměty). Pokud není actor - uživatel přihlášen, po přihlášení se mu rozšířené informace zobrazí. | 1   | UC3 | Realizováno v rámci prototypu |
| F012 | Editace údajů o uživateli v uživatelském profilu | Actor - registrovaný uživatel, který je přihlášen, může na svém profilu editovat údaje o své osobě: Křestní jméno, příjmení, email, telefon, číslo pasu, pohlaví, nejvyšší dosažené vzdělání, národnost, datum narození, místo narození, adresu trvalého bydliště, kontaktní adresu, předešlé studium. | 1   | UC6 | Realizováno v rámci prototypu |
| F013 | Založení přihlášky ke studijnímu programu | Actor - přihlášený uživatel může vybrat konkrétní studijní program a kliknutím na tlačítko „APPLY” založit přihlášku (Application) k vybranému studijnímu programu. | 1   | UC7 | Realizováno v rámci prototypu |
| F014 | Předvyplnění údajů o uživateli v založené přihlášce | Actor - systém vyplní z údajů o uživateli z uživatelského profilu přihlášeného registrovaného uživatele údaje v založené přihlášce. | 1   | UC7 | Realizováno v rámci prototypu |
| F015 | Editace údajů ve formuláři založené přihlášky ke studijnímu programu | Actor - přihlášený uživatel může editovat údaje na jím založené rozpracované přihlášce. | 1   | UC7 | Realizováno v rámci prototypu |
| F016 | Kontrola vyplnění údajů v založené přihlášce před pokračováním do dalšího kroku přihlášky | Actor - systém zkontroluje, že všechny povinné údaje o uživateli jsou vyplněny, nekontroluje věcnou správnost údajů. Údaje o uživateli jsou nastaveny jako povinné, tedy pokud nejsou všechny vyplněny, tak systém nepustí registrovaného uživatele do dalšího kroku procesu podávání přihlášky. Přihláška obsahuje povinná pole pro vyplnění adresy trvalého pobytu. | 1   | UC7 | Realizováno v rámci prototypu |
| F017 | Nabídka dalších služeb při zpracování přihlášky | Po vyplnění údajů o uživateli se registrovanému uživateli nabídnou další služby, které si volí pomocí checkboxů.<br><br>Zvolí-li checkbox “Do you need any other special services?“ – zobrazí se mu volné textové pole, kam může vepsat další požadavky. | 1   | UC7 | Realizováno v rámci prototypu |
| F018 | Nahrávání povinných příloh k rozpracované (založené) přihlášce | Actor - přihlášený uživatel může ke své založené přihlášce ke studijnímu programu nahrávat či mazat povinné přílohy. Formát těchto příloh má být standardní: jpeg, png, pdf, docx, pptx, xls. | 1   | UC7 | Realizováno v rámci prototypu |
| F019 | Kontrola nahrání povinných příloh k přihlášce | Actor - systém má před odchodem z nahrávání příloh zkontrolovat, zda byly povinné soubory nahrány. Systém nebude kontrolovat obsah. | 1   | UC7 | Realizováno v rámci prototypu |
| F020 | Kontrola formátu přílohy | Actor - systém má před akcí dokončení nahraní příloh zkontrolovat, zda jsou přílohy v povoleném formátu. | 1   | UC7 | Realizováno v rámci prototypu |
| F021 | Dokončení přihlášky ke studijnímu programu | Actor - přihlášený uživatel může prostřednictvím tlačítka dokončit a odeslat přihlášku (“SUBMIT”) dokončit přihlášku. Po jejím dokončení již přihlášku nelze v aplikaci měnit (ani nahrávat či mazat přílohy). | 1   | UC7 | Realizováno v rámci prototypu |
| F022 | Zaslání automatického e-mailu uživateli, který dokončil přihlášku | Actor - systém po dokončení přihlášky, tj. po stisknutí tlačítka dokončit a odeslat (“SUBMIT”) zašle e-mail s potvrzením o dokončení přihlášky a informací, že se s ním zadavatel e-mailově nebo telefonicky spojí. Zároveň bude v tomto e-mailu uvedena e-mailová adresa, prostřednictvím které se může registrovaný uživatel informovat o dalším postupu. | 1   | UC7 | Realizováno v rámci prototypu |
| F023 | Zaslání automatického e-mailu na e-mailovou adresu zadavatele o dokončení přihlášky | Actor - systém po dokončení přihlášky, tj. po stisknutí tlačítka dokončit a odeslat (“Submit Application”) zašle e-mail notifikaci na e-mailovou adresu [info@czechuni.cz](mailto:info@czechuni.cz) o žádosti o přihlášení do studijního programu. | 1   | UC7 | Realizováno v rámci prototypu |
| F024 | Průběžné ukládání formuláře založené přihlášky uživatelem | Actor - přihlášený uživatel může průběžně ukládat přihlášku prostřednictvím tlačítka “SAVE & EXIT” (uložit a opustit přihlášku). Toto tlačítko mu uloží přihlášku do uživatelského profilu a může se k ní vrátit a editovat ji až do jejího dokončení.<br><br>Kliknutím na tlačítko “CONTINUE” v procesu vyplňování založené přihlášky dojde k uložení vyplněných údajů a pokračování na dalším kroku přihlášky. | 1   | UC7 | Realizováno v rámci prototypu |
| F025 | Uložení dokončené přihlášky v uživatelském profilu | Actor - systém po dokončení přihlášky, tj. po stisknutí tlačítka dokončit a odeslat ("SUBMIT”) uloží přihlášku v uživatelském profilu registrovaného uživatele. | 1   | UC7 |     |
| F026 | Kontaktní formulář “Contact Us” | Actor - registrovaný uživatel, který je přihlášen může přes tlačítko “Contact Us” vyplnit kontaktní formulář, ve kterém ve volném poli “Question” specifikuje předmět svého dotazu, nápověda v textovém poli: „Write your question here...“<br><br>Actor - neregistrovaný uživatel je po kliknutí na tlačítko “Contact Us” naveden na formulář, ve kterém vyplní registrační údaje: jméno, příjmení, telefon, mail (First name, Last name, Email, Phone) a samotnou otázku.<br><br>V případě, že se chce neregistrovaný uživatel současně s otázkou i registrovat, tak může zaškrtnout check-box “I want to register” a vyplnit své nejvyšší dosažené vzdělání. Národnost, heslo a potvrzení hesla (Highest Education Level, Nationality, Password, Confirm Password). Pro postup dále uvedený není samotná registrace neregistrovaného uživatele podmínkou. Po vyplnění kontaktního formuláře a jeho uzavření přes tlačítko “SEND” aplikace zasílá na e-mailovou adresu [info@czechuni.cz](mailto:info@czechuni.cz) e-mail s vyplněnými poli kontaktního formuláře. Tlačítko “Contact Us” je umístěno u každého studijního programu a je též umístěno v horní a dolní liště. Jeho funkcionalita je vždy stejná. | 1   | UC8 | Realizováno v rámci prototypu |
| F027 | Správa studijních programů | Actor - administrátor a správce studijních programů můžou přidávat, editovat, zneaktivnit a mazat studijní programy (Administrátor může navíc klonovat studijní programy).<br><br>Actor - správce vysoké školy může přidávat, aktualizovat, editovat, zneaktivnit a mazat studijní programy vysoké školy, jejíž je správce.<br><br>tj. Mohou upravovat obecně platné atributy, specifické atributy, detail studijního programu. | 1   | UC17, UC18, UC19, UC27 |     |
| F028 | Určení povinných příloh přihlášky | Actor - administrátor a správce studijních programů mohou určit ke každému studijnímu programu typ příloh podle speciálního číselníku, které budou povinné pro dokončení přihlášky k tomuto studijnímu programu.<br><br>Actor - správce vysoké školy může určit ke studijním programům vysoké školy, jejíž je správce, přílohy podle speciálního číselníku, které budou povinné pro dokončení přihlášky k tomuto studijnímu programu. | 2   | UC17, UC18 |     |
| F029 | Založení, editace, zneaktivnění vysoké školy | Actor - administrátor a správce studijních programů může založit profil vysoké školy.<br><br>Actor - administrátor a správce studijních programů a správce vysoké školy mohou editovat její atributy. Pokud editují atributy o vysoké škole, tak se tato změna projeví ve všech studijních programech, které se k této vysoké škole váží.<br><br>Actor - administrátor může zneaktivnit profil vysoké školy. Pokud profil vysoké školy zneaktivní, zneaktivní se studijní programy, který se váží na tuto vysokou školu. | 1   | UC14, UC15, UC16 |     |
| F030 | Správa nabídky služeb | Actor - administrátor má možnost založit, editovat a zneaktivnit nabízené služby. Může upravit název služby a její popis. | 3   | UC13 |     |
| F031 | Správa přihlášek | Actor - administrátor může založit, editovat a odstranit přihlášky. Dále může zobrazit detail přihlášky a editovat dokončenou přihlášku. | 1   | UC22 |     |
| F032 | Zobrazení a zneaktivnění národností pro účty správců | Actor - administrátor může rozhodnout o tom, které národnosti se zobrazí správci registrovanému uživateli. | 2   | UC24 |     |
| F033 | Zobrazení a zneaktivnění jazyků pro studijní programy pro účty správců | Actor - admninistrátor může rozhodnout o tom, které jazyky studijního programu se zobrazí správci studijních programů a správci vysoké školy. | 2   | UC25 |     |
| F034 | Správa zaměření studijních programů | Actor - administrátor může spravovat, přidávat, editovat, smazat a zneaktivnit zaměření studijních programů (Field of Study). Do těchto kategorií se následně zařazují studijní programy. | 2   | UC29 |     |
| F035 | Lokalizace do čínštiny | Actor - neregistrovaný i registrovaný uživatel může přepnout jazyk aplikace do jazyka čínština. Systém následně zobrazí UI v čínštině (nezobrazí v čínštině informace o studijním programu a o vysoké škole, zobrazí pouze klientské informace). | 3   | UC23 |     |
| F036 | Zobrazení zaměření studijních programů | Actor - registrovaný a neregistrovaný uživatel může na stránce “Find your Education” kliknout na specifické zaměření studijného programu. Po této akci je přesměrován na stránku “Programmes”, kde je již aktivní filtr na zaměření programu (“Field of Study”), podle vybraného zaměření. | 1   | UC2 |     |
| F037 | Zobrazení aktivních filtrů | Rozšíření filtrování studijních programů mezi studijními programy, tak aby byly vidět aktivní filtry. | 2   | UC2 |     |
| F038 | Správa profilu správce vysoké školy | Actor - administrátor může editovat profil správce vysoké školy, může si zobrazit informace o správci vysoké školy a může smazat jeho profil. | 3   | UC15 |     |
| F039 | Zobrazení katalogu vysokých škol | Actor - registrovaný i neregistrovaný uživatel si může zobrazit seznam vysokých škol, které nabízejí studijní programy v angličtině. | 1   | UC30 |     |
| F040 | Zobrazení stránky “Study in Czechia” | Actor - registrovaný i neregistrovaný uživatel si může zobrazit informace o studiu na českých vysokých školách a o životě v Česku. | 3   | UC10 |     |
| F041 | Zobrazení stránky „How to apply“ | Actor - registrovaný i neregistrovaný uživatel si může zobrazit informace o tom, jak se přihlásit na vysokou školu v ČR. | 3   | UC26 |     |
| F042 | Zobrazení stránky “About Us” | Actor - registrovaný i neregistrovaný uživatel si může zobrazit informace o společnosti Czech Education. | 3   | UC9 |     |
| F043 | Detail vysoké školy | Actor - registrovaný i neregistrovaný uživatel musí mít možnost zobrazit si detail vysoké školy, který bude obsahovat fotku vysoké školy, popis školy, kontaktní údaje, odkazy na sociální sítě, doplňující informace, mapu a první 3 studijní programy s možností zobrazit více. | 1   | UC4 |     |
| F044 | Přidání správce vysoké školy a správce studijních programů | Actor - admninistrátor může u registrovaných uživatelů změnit jejich roli na správce studijních programů nebo správce vysoké školy. |     | UC20 |     |

# Nefunkční požadavky (požadavky na kvalitu)

## Použitelnost (Usability)

| ID požadavku | Název požadavku | Podrobný popis | Priorita<br><br>(1… nejvyšší priorita, 5…nejnižší priorita) |
| --- | --- | --- | --- |
| POU001 | Jazyk aplikace | Stránky aplikace bude možné zobrazit v anglickém a čínském jazyce (pouze klientské informace). Případná komunikace s vážnými uchazeči bude mimo aplikaci podle rozhodnutí zadavatele. | 1   |
| POU002 | Responzivní design aplikace | Je požadováno, aby byly v aplikaci všechny funkcionality, odkazy, záložky a popisy dobře ovladatelné a viditelné pro uživatele využívající počítač, mobilní telefon nebo tablet. | 1   |
| POU003 | Intuitivní ovládání | Je vyžadováno, aby použití aplikace bylo intuitivní. Aby nový uživatel neměl problém se v aplikaci orientovat a využívat její funkcionalitu bez obtížností. | 2   |

## Spolehlivost (Reliability)

| ID požadavku | Název požadavku | Podrobný popis | Priorita<br><br>(1… nejvyšší priorita, 5…nejnižší priorita) |
| --- | --- | --- | --- |
| SPO001 | Dostupnost aplikace | Dostupnost systému je vyžadována 95 procentní. Maximální nedostupnost aplikace během týdne je 8,5 hodiny. Maximální nedostupnost aplikace během dne je 1,2 hodiny.<br><br>(Tedy maximální nedostupnost systému tvoří 438 hodin za rok.) | 2   |
| SPO002 | Zálohování dat | Je požadováno, aby se data zálohovala jednou za týden, aby se předešlo jejich ztrátě.<br><br>Záloha bude probíhat automaticky přes hosting Wedos. | 3   |
| SPO003 | Robustnost systému | Dojde-li k výpadku systému, tak je vyžadováno, aby došlo k obnově systému do 12 hodin. | 5   |

## Výkon (Performance)

| ID požadavku | Název požadavku | Podrobný popis | Priorita<br><br>(1… nejvyšší priorita, 5…nejnižší priorita) |
| --- | --- | --- | --- |
| VYK001 | Doba odezvy | Doba odezvy aplikace by měla být maximálně 5 vteřin při rozkliknutí studijních programů, při prohlížení uživatelského profilu a při otevírání formuláře přihlášky.<br><br>Dojde-li k přesáhnutí této doby. je vyžadováno zobrazení spinneru, který značí, že načítání probíhá, ale pouze trvá déle. | 1   |
| VYK02 | Souběžná práce uživatelů | Systém musí být schopen obsloužit najednou maximálně 1000 uživatelů, aniž by docházelo k zpomalení aplikace nebo omezení funkcionality. | 3   |

## Podpora (Supportability)

V rámci projektu vývoje aplikace CzechUni nejsou požadavky na podporu.

# Rozhraní

## Uživatelské rozhraní

Ze strany hlavních uživatelů, tedy zájemců o studium v České republice, se jedná o katalog, který zobrazuje studijní programy, které lze studovat v angličtině. V katalogu má uživatel možnost zobrazit si detail programu, zažádat o zaslání dodatečných informací o programu anebo vyplnit a podat přihlášku na konkrétní program (je-li registrovaný). Dále může uživatel přes kontaktní formulář zažádat o pomoc nebo editovat své údaje ve svém profilu, je-li v aplikaci zaregistrován a přihlášen. Uživatel si také může zobrazit stránky “About Us”, “Study in Czechia”, “How to Apply” a může si částečně zobrazit aplikaci v čínštině.

Aplikace musí být responzivní, celé rozhraní musí být použitelné na počítači, tabletu i telefonu a musí být uživatelsky přívětivé, aby neměl žádný uživatel problém se v aplikaci orientovat a mohl ji bez problému používat.

Aplikaci bude také používat správce studijních programů, který spravuje katalog studijních programů a profily vysokých škol. Bude mu zpřístupněno uživatelské rozhraní pro administraci, kde bude moci studijní programy a profily vysokých škol spravovat. Další rolí je správce vysoké školy, kterému bude zpřístupněno rozhraní „Správa“, která umožní uživateli spravovat informace o své vysoké škole a informace o studijních programech své vysoké školy. Posledním typem uživatele je administrátor, který může spravovat studijní programy stejně jako správce studijních programů, dále nabídku služeb a může také editovat údaje na profilu uživatele a mazat jejich účty, tudíž je potřeba aby i funkcionalita editace profilu byla snadno proveditelná a přívětivá.

Uživatelské rozhraní budou užívat desítky až stovky uživatelů, kterými budou zejména zahraniční studenti. Aplikace bude možnost používat v anglickém a čínském jazyce. Nejvíce uživatelů je očekáváno v termínech přihlášek na vysokou školu.

### vzhled (Look & Feel)

| ID požadavku | Název požadavku | Podrobný popis | Priorita<br><br>(1… nejvyšší priorita, 5…nejnižší priorita) |
| --- | --- | --- | --- |
| VHZ001 | Styl aplikace a barevné schéma | Aplikace má obsahovat logo společnosti v horní sekci stránky. Aplikace bude v barvách Czech Education. | 1   |
| VHZ002 | Fotky vysokých škol | Je požadováno, aby na detailu studijního programu a vysoké školy byla fotka dané vysoké školy. | 1   |

### Rozložení a navigace

Rozložení, organizace obrazovek a navigace se řídí podle návrhu, který byl akceptován zadavatelem.

| ID požadavku | Název požadavku | Podrobný popis | Priorita<br><br>(1… nejvyšší priorita, 5…nejnižší priorita) |
| --- | --- | --- | --- |
| ROZ001 | Vrchní lišta | Všechny stránky obsahují vrchní lištu stránky, která obsahuje odkaz na „ Find your Education “(domovskou obrazovku), Programmes (katalog studijních programů) “Study in Czechia”. “How to Apply”, “About Us”, “Other Services” a na stránku „Contact Us“, která uživatele odkáže na kontaktní formulář, kde může zažádat o pomoc nebo radu.<br><br>Pro administrátora a správce vysoké školy a správce studijních programů je ještě přidán odkaz “Administration” (Administrace).<br><br>Dále vrchní lišta obsahuje tlačítko „Log in“ a „Register“, které odkazují zájemce o studium k registraci nebo k přihlášení do svého účtu. | 1   |
| ROZ002 | Filtr | Na stránce s katalogem studijních programů, musí být filtr, podle kterého je možné filtrovat studijní programy. | 1   |
| ROZ003 | Katalog | Stránka “Programmes” obsahuje katalog studijních programů. Katalog je vyobrazen pomocí dlaždic. | 1   |
| ROZ004 | Detail programu | Detail programu obsahuje fotku vysoké školy, atributy programu, tlačítko pro podání přihlášky, popis programu, popis univerzity, tlačítko pro zobrazení dalších informací a případné další informace a tlačítko „Contact Us“, po kterém se otevře kontaktní formulář pro zaslání více informací nebo pro zaslaní dotazu. | 1   |
| ROZ005 | Spodní lišta | Každá obrazovka obsahuje spodní lištu, na které jsou odkazy na sekci „Contact Us“ a odkaz na sekci „Terms of Use“ (Podmínky použití) a „Privacy Policy“ (Pravidla ochrany osobních údajů). | 1   |
| ROZ006 | Contact Us - kontaktní formulář | Po kliknutí na tlačítko „ Contact Us” je uživatel přesměrován na novou stránku, kde je kontaktní formulář, kde se může registrovaný i neregistrovaný uživatel zeptat na dodatečnou informaci nebo zažádat o pomoc. | 1   |
| ROZ007 | Detail vysoké školy | Detail vysoké školy bude obsahovat fotku vysoké školy, popis školy, kontaktní údaje, mapu a první 3 studijní programy s možností zobrazit více. | 1   |

### Konzistence

| ID požadavku | Název požadavku | Podrobný popis | Priorita<br><br>(1… nejvyšší priorita, 5…nejnižší priorita) |
| --- | --- | --- | --- |
| KON001 | Nevyžadována konzistence s jinými systémy zadavatele | Aplikace je samostatně stojící mimo všechny ostatní systémy zadavatele. | 1   |
| KON002 | Konzistence terminologie | Terminologie používaná v systému musí odpovídat terminologii definované ve Slovníku pojmů. | 1   |

### Personalizace a customizace

Požadavky na personalizaci a customizaci nejsou.

## Rozhraní na externí systémy nebo zařízení

| ID požadavku | Název požadavku | Podrobný popis | Priorita<br><br>(1… nejvyšší priorita, 5…nejnižší priorita) |
| --- | --- | --- | --- |
| ROZ001 | Nevyžadována konzistence s jinými systémy zadavatele | Aplikace je samostatně stojící mimo všechny ostatní systémy zadavatele | 1   |
| ROZ002 | Rozhraní pro počítače | Aplikace musí být přístupná přes webový prohlížeč s rozhraním lokalizovaným pro počítač. | 1   |
| ROZ003 | Rozhraní pro tablety a telefony | Aplikace musí být přístupná přes webový prohlížeč s rozhraním lokalizovaným pro tablety a telefony. | 1   |

# Obchodní pravidla

Požadavky na obchodní pravidla v rámci tohoto projektu nejsou definovány.

# Systémová omezení

| ID požadavku | Název požadavku | Podrobný popis | Priorita<br><br>(1… nejvyšší priorita, 5…nejnižší priorita) |
| --- | --- | --- | --- |
| SYS001 | Připojení k systému | Systém bude přístupný pro všechny typy uživatelů přes webové rozhraní. | 1   |
| SYS002 | Podpora prohlížečů | Systém musí být kompatibilní s prohlížeči Microsoft Edge, Chrome, Mozilla Firefox a Safari. | 2   |

# Respektované standardy

| ID požadavku | Název požadavku | Podrobný popis | Priorita<br><br>(1… nejvyšší priorita, 5…nejnižší priorita) |
| --- | --- | --- | --- |
| STA001 | GDPR | Systém bude odpovídat Obecnému nařízení o ochraně osobních údajů (GDPR) - Nařízení (EU) 2016/679 a zákonu č. 110/2019 Sb. O zpracování osobních údajů. Při poskytnutí kontaktních údajů a následně též dalších údajů pro vytvoření přihlášky bude aplikace zpracovávat osobní údaje, tedy zadavatel bude správce a zpracovatel osobních údajů. Uživatel bude informován, že zároveň se zřízením uživatelského účtu (registrace) souhlasí se zpracováním údajů (registračních) a zároveň mu budou poskytnuty doprovodné informace. | 1   |

# Požadavky na dokumentaci

| ID požadavku | Název požadavku | Podrobný popis | Priorita<br><br>(1… nejvyšší priorita, 5…nejnižší priorita) |
| --- | --- | --- | --- |
| DOK001 | Dokumentace analýzy podle MMSP | V rámci projektu je vyžadováno předání dokumentace, která se týká analýzy systému, jak uvádí metodika MMSP, ke schválení zadavatelem.  <br>Předávané dokumenty: Interview se zadavatelem, Vize projektu, Slovník pojmů, Požadavky, Use Case. | 1   |
| DOK002 | Dokumentace testování dle MMSP | V rámci projektu je vyžadováno předání dokumentace, která se týká testování softwaru, jak uvádí metodika MMSP, ke schválení zadavatelem.  <br>Předávané dokumenty: Plán testů, Návrh akceptačních kritérií, Záznam výsledku testů. | 1   |
| DOK003 | Dokumentace řízení projektu dle MMSP | V rámci projektu bude zadavateli předána dokumentace týkající se disciplíny řízení projektu ke schválení.<br><br>Předávané dokumenty: Plán projektu, Plán iterace. | 1   |
| DOK004 | Uživatelská příručka | Uživatelská příručka bude obsahovat popis všech funkcionalit vyvíjeného softwaru. | 4   |
| DOK005 | Dokumentace vývoje dle MMSP | V rámci projektu je vyžadováno předání dokumentace, která se týká vývoje systému, jak uvádí metodika MMSP, ke schválení zadavatelem.  <br>Předávané dokumenty: Popis architektury, Zdrojový kód (s anglickým komentářem), Class diagram | 1   |

# Bezpečnost

| ID požadavku | Název požadavku | Podrobný popis | Priorita<br><br>(1… nejvyšší priorita, 5…nejnižší priorita) |
| --- | --- | --- | --- |
| BEZ001 | Ochrana přístupu do databáze | Databáze musí být přístupná pouze pro Administrátora. | 1   |
| BEZ002 | Použití HTTPS | Při přístupu na stránku je vyžadováno šifrované připojení (HTTPS). | 1   |
| BEZ003 | Bezpečnost hesla | Je požadováno, aby systém po uživatelích vyžadoval heslo, které bude dlouhé alespoň 8 znaků a musí obsahovat malá a velká písmena a číslice. | 1   |
| BEZ004 | Verifikace emailu | Po odeslání registračního formuláře, bude uživateli zaslán verifikační email, který bude muset uživatel potvrdit, aby se mohl přihlásit. | 1   |
| BEZ005 | CSRF ochrana | Při vyplňování veškerých formulářů v aplikaci bude mít systém implementovanou CSRF ochranu. | 1   |
| BEZ006 | Role uživatele | Systém bude podle role uživatele udělovat přístup.  <br>**Neregistrovaný uživatel**: Prohlížení katalogu, Prohlížení detailu programu a vysoké školy<br><br>**Registrovaný uživatel**: Prohlížení katalogu, Prohlížení detailu programu a vysoké školy, Čtení rozšířených informací, Přihlašování, Správa profilu  <br>**Správce studijních programů**: Správa studijních programů a profilů vysokých škol<br><br>**Správce vysoké školy**: Správa profilu vysoké školy (pouze té které je správce), Správa studijních programů (té vysoké školy jíž je správcem)<br><br>**Administrátor**: Správa studijních programů, Správa profilů registrovaných uživatelů, správa dalších poskytovaných služeb, správa příloh, správa vysokých škol, správa přihlášek, správa národností, správa zaměření studijních programů, správa jazyků, správa databáze. | 2   |