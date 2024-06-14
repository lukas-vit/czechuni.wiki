[4IT442_Aplikace_zahranicni_studenti_zadani_LS2023.pdf](uploads/f98f19fa7130bfed0383edb61db8ea97/4IT442_Aplikace_zahranicni_studenti_zadani_LS2023.pdf)

```
KIT | Jen pro potřebu výuky 4IT44 2
```
# CZECH UNI

# WEBOVÁ APLIKACE PRO ZAHRANIČNÍ

# STUDENTY

**Byznys požadavky na funkcionalitu aplikace**

Autoři: KIT - Alena Buchalcevová
Poslední aktualizace: 13. 02 .20 23
Jméno souboru: 4IT442_Aplikace_zahranicni_studenti_zadani_LS 2023 .docx


## OBSAH

- 1. ÚVOD
- 2. ZÁKLADNÍ CHARAKTERISTIKA POTŘEB
- 3. DETAILNÍ SPECIFIKACE POŽADAVKŮ
   - 3.1. Základní funkcionalita systému
   - 3.2. Katalog vysokoškolských programů v angličtině
   - 3.3. Přihlašování studenta do vybraných vysokoškolských programů
   - 3.4. Obecné požadavky
- 4. ZÁVĚR


## 1. ÚVOD

Dokument obsahuje byznys zadání pro realizaci webové aplikace pro zahraniční
studenty, kteří chtějí studovat v České republice vysokoškolské studijní programy v cizích
jazycích. Firma Czech Education nabízí zahraničním studentům zajištění studia na
českých vysokých školách, které probíhá v anglickém jazyce. Firma nabízí pomoc
s výběrem vhodného studijního programu pomocí rozsáhlé databáze studijních programů,
poskytuje individuální konzultace, pomáhá s přihláškou na univerzitu a kontroluje splnění
všech formálních požadavků. Nabízí také pomoc se získáním víz pro dlouhodobé studium,
ubytováním na kolejích a začleněním do české kultury. V neposlední řadě poskytuje
podporu v rodném jazyce studentů a řešení krizových situací.

Požadavky jsou v tomto dokumentu popsány hrubě, detailní analýzu provede tým
přímo se zástupcem zákazníka – firmy Czech Education.


## 2. ZÁKLADNÍ CHARAKTERISTIKA POTŘEB

Webová aplikace bude sloužit primárně pro správu katalogu vysokoškolských
studijních programů v angličtině realizovaných v České republice, ze kterého si budou
studenti moci vybrat svůj studijní program a zažádat o přihlášení do programu.


## 3. DETAILNÍ SPECIFIKACE POŽADAVKŮ

```
Tato část se zabývá podrobnějšími požadavky na fungování aplikace.
```
### 3.1. Základní funkcionalita systému

Od aplikace očekáváme, že bude webová, bude mít jednotné uživatelské rozhraní
s responzivním designem pro zobrazení na mobilních zařízeních a bude v anglickém
jazyce. Základní funkcí aplikace bude správa katalogu vysokoškolských studijních
programů v angličtině a jeho zobrazení s možností filtrování podle jednotlivých atributů.
V detailu studijního programu budou dostupné všechny potřebné informace. Studenti,
kteří vyplní své kontaktní údaje, si budou moci vyžádat dodatečné informace o studijním
programu. Vážným zájemcům o studium přidělí administrátor uživatelské jméno a heslo,
které jim zašle emailem, a s těmito údaji se může student přihlásit ke studiu jednoho či
více studijních programů.

```
Následuje přehled hlavních funkcionalit systému a přehled hlavních atributů entit.
```
### 3.2. Katalog vysokoškolských programů v angličtině

### v angličtině

Aplikace musí umožňovat správu a zobrazení vysokoškolských studijních programů
v angličtině, které jsou nabízeny pro zahraniční studenty v České republice. Studijní
program má atributy platné po celou dobu akreditace a potom jsou pro každý rok
(semestr) specifické údaje konání studijního programu.

**Obecně platné atributy studijního programu jsou** :

```
o název studijního programu
o vysoká škola (samostatná entita)
o typ programu (bakalářské, magisterské, Ph.D., MBA)- číselník
o druh studia (standardní, kombinované, distanční) – číselník
o zaměření (ekonomie, finance, IT, marketing)
o délka studia v letech
o jazyk studia - číselník
o popis programu (text)
o studované předměty (text)
o požadavky pro přijetí (text)
```

```
o požadované přílohy – diplom, životopis, certifikát z angličtiny, doporučení –
číselník (více příloh u studijního programu)
```
**Specifické atributy konání studijního programu jsou** :

```
o začátek programu (měsíc, rok)
o lokace
o cena programu v EUR
o deadline přihlašování – (datum, čas)
```
Následuje seznam hlavních funkcionalit katalogu:

```
o Zobrazení vysokoškolských studijních programů v přehledné a uživatelsky
přívětivé podobě seznamu s hlavními atributy (obecné a specifické pro
aktuální období) a s možností rozkliknout na detail studijního programu
se všemi údaji.
o Hlavní atributy v přehledu:
```
- název studijního programu
- vysoká škola
- typ programu
- krátký popis programu
o Detail programu se všemi základními atributy programu
o Filtrování programů v katalogu podle atributů:
- název programu
- vysoká škola
- typ programu
- zaměření - číselník
- začátek programu
- lokace
- cena
o Založení studijního programu do katalogu
o Editace studijního programu
o Tlačítko Více informací v detailu programu
o Možnost zažádat si o více informací o programu prostřednictvím online
kontaktního formuláře. Kontaktní formulář bude obsahovat následující údaje:
- křestní jméno
- příjmení
- národnost - číselník
- nejvyšší dosažené vzdělání - číselník
- email
- telefon
o Souhlas s poskytnutím osobních údajů (GDPR)


```
o Zasílání automatických potvrzení emailem studentům při vyplnění
kontaktního formuláře
o Informace z kontaktního formuláře se uloží do databáze a odešle se
automatické emailové upozornění o žádosti o více informací na kontaktní
email info@czecheducation.com
```
### 3.3. Přihlašování studenta do vybraných vysokoškolských programů

### programu

Aplikace musí umožňovat online přihlašování studentů do studijních programů
nabízených v katalogu. Vážným zájemcům o studium přidělí administrátor uživatelské
jméno a heslo, které jim zašle emailem, a s těmito údaji se může student přihlásit ke
studiu jednoho či více studijních programů.

Následuje seznam hlavních funkcionalit přihlašování:

```
o Přihlášení na studijní program(y)
o Vyplnění požadovaných údajů studenta v přihlašovacím formuláři s možností
průběžného uložení
o Odeslání žádosti studenta o studium studijního programu (ů) včetně příloh
o Uložení všech údajů z přihlašovacího formuláře do databáze včetně příloh
(docx, pdf, jpg, apod.)
o Zasílání automatických emailů studentům při odeslání přihlášky
o Odeslání automatického emailového upozornění o žádosti o přihlášení do
programu na kontaktní email info@czecheducation.com
o Vyplnění následujících údajů studenta v přihlašovací aplikaci, resp. formuláři:
1.blok – vyplnění údajů do polí
```
- křestní jméno
- druhé jméno
- příjmení
- titul
- národnost
- datum narození
- místo narození
- země narození
- pohlaví
- adresa trvalého bydliště
- kontaktní adresa
- číslo pasu
- email
- telefon
- předešlé studium střední školy
    ▪ název školy
    ▪ rok ukončení


```
▪ země studia
```
- předešlé univerzitní studium
    ▪ název školy
    ▪ obor
    ▪ zaměření oboru
    ▪ rok zahájení
    ▪ rok ukončení
    ▪ země studia
- Souhlas s poskytnutím osobních údajů (GDPR)
    -
**2. blok – zaškrtnutí možností**
- Mám zájem o zdravotní pojištění v ČR
- Mám zájem o kolej v ČR
- Mám zájem o pronájem bytu v ČR
- Mám speciální požadavky (postižení, invalidita)
**3.blok – přidávání programů**
- zvolení vybraného konání programu
- přidávání dalších konání programů, o které má student zájem (vše
v jedné přihlášce)
**4.blok – nahrávání příloh**
- přílohy nutné pro přihlášení do VŠ studia (diplom ze střední
školy/vysokoškolský diplom, doklad o studijních výsledcích)
- přílohy podle požadavků jednotlivých programů (CV, motivační dopis,
certifikát z Aj, doporučení, apod.)
- přílohy dynamicky napojeny na definované požadované přílohy
programů, měnící se podle jednotlivých programů

### 3.4. Obecné požadavky

Systém musí splňovat běžné požadavky na uživatelskou přívětivost a především
konzistenci dat. Mezi tyto požadavky patří maximální možná validace vstupů od
uživatele, možnost filtrace a třídění zobrazovaných dat (v tabulkové formě) a rozumná
doba odezvy systému. Mezi hlavní nefunkční požadavky patří rychlé vyhledávání,
intuitivní ovládání a přehlednost zobrazovaných dat. Dále je požadována 95% dostupnost
systému, zálohování dat jednou za 2 dny pro případ poruchy nebo ztráty dat. Je
požadován přístup na web i pro uživatele připojené přes mobilní telefon a tablet.


## 4. ZÁVĚR

Tento dokument se zabývá specifikací požadavků na webovou aplikaci pro
zahraniční studenty. Je třeba také zohlednit fakt, že ne všechny požadavky je možné
zcela přesně dopředu určit, a tak je nutné vzít v úvahu, že systém bude v budoucnu
přizpůsobován dalším potřebám. Jeho návrh a realizace musí proto umožňovat budoucí
změny.


