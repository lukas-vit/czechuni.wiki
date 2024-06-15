# Popis architektury CzechUni

# Úvod

## Účel

Cílem dokumentu je poskytnout srozumitelný a detailní popis architektury pro všechny zainteresované strany, jako jsou vývojáři, architekti, testeři, analytici a zákazníci. To umožní všem týmům pracovat na projektu s porozuměním architektury a zabezpečí, že všichni budou mít stejnou představu o struktuře a fungování celého informačního systému nebo aplikace.

## Rozsah

Dokument obsahuje základní vymezeni projektu a jednotlivá architektonická rozhodnutí.

## Definice a zkratky

Techstack – Termín se používá v kontextu softwarového vývoje a odkazuje se na soubor technologií, programovacích jazyků, frameworků a nástrojů, které jsou používány k vývoji a provozu webových a mobilních aplikací.

CSS – Cascading style sheet, slouží k nastylováni webové stránky

PHP – Skriptovací programovací jazyk, který je často používán pro vytváření dynamických webových stránek a aplikací. Je to jeden z nejpopulárnějších jazyků pro web development, protože je snadno použitelný a může být snadno integrován s různými databázovými systémy, webovými servery a dalšími technologiemi.

## Odkazy

Zadání - [4IT442_Aplikace_zahranicni_studenti_zadani_LS2023.pdf](https://vse.sharepoint.com/:b:/s/teams-22742/EdOfmvfK6kBBtgd_fUihUZsBLvY4XavYHgTzKVHWEn97iw?e=Cv9i10)

## Historie verzí

| Datum | Verze | Popis | Autor |
| --- | --- | --- | --- |
| 24.02.2023 | 0.1 | Přidány ADR | JL  |
| 25.02.2023 | 0.2 | Přidán úvod | JL  |
| 27.02.2023 | 1.0 | Dokončena původní verze dokumentu | JL  |
| 7.03.2023 | 1.0 | Přidány komentáře | AB  |
| 12..03.2023 | 1.1 | Upraven dokument podle komentářů | JL  |
| 09.04.2023 | 1.2 | Upraven dokument podle komentářů dále | JL  |
| 16.04.2023 | 1.3 | Přidán diagram a ADR o TailwindCSS | JL  |

# Základní vymezení

## Požadavky a omezení

Požadavky jsou zapsány v dokumentu [Pozadavky.docx](https://vse.sharepoint.com/sites/teams-22742/_layouts/15/Doc.aspx?sourcedoc=%7B379175CA-88EE-4A03-9CB1-426B17BEBC09%7D&file=Pozadavky_Czech%20UNI%20Webov%C3%A1%20aplikace%20pro%20zahrani%C4%8Dn%C3%AD%20studenty.docx&action=default&mobileredirect=true)

Projekt je pouze omezen časovým intervalem, což je od 17.4.2023 do 15.5.2023.

## Vyber třívrstvé architektury

### Kontext

Potřebujeme vyvinout webovou aplikaci, která bude sloužit k prezentaci a správě informací v databázi. Aplikace bude obsahovat uživatelské rozhraní, které umožní uživatelům procházet a vyhledávat data, přidávat a aktualizovat záznamy v databázi. Potřebujeme zvolit vhodnou architekturu pro naši webovou aplikaci, která bude umožňovat oddělení prezentační, aplikační a datové vrstvy.

### Rozhodnutí

Rozhodli jsme se zvolit třívrstvou architekturu pro naši webovou aplikaci, která bude oddělovat prezentační, aplikační a datovou vrstvu. Toto rozhodnutí jsme učinili na základě následujících důvodů:

- **Oddělení prezentační, aplikační a datové vrstvy:** Třívrstvá architektura umožňuje oddělení prezentační, aplikační a datové vrstvy, což zlepšuje modularitu a usnadňuje údržbu kódu. To také znamená, že můžeme snadněji měnit nebo aktualizovat jednotlivé vrstvy bez toho, aby se to projevilo na ostatních vrstvách.
- **Jednoduchost a přehlednost:** Třívrstvá architektura je relativně jednoduchá a snadno pochopitelná. To usnadňuje práci vývojářům a umožňuje rychlejší vývoj.
- **Škálovatelnost:** Třívrstvá architektura je škálovatelná, což znamená, že můžeme přidat další serverové prostředky pro datovou vrstvu nebo aplikační vrstvu, když se zvyšuje zátěž aplikace.

Rizika:

- Nepřiměřené rozdělení vrstev: Pokud není vývojáři věnována dostatečná pozornost při rozhodování o tom, co patří do prezentační vrstvy, co patří do aplikační vrstvy a co patří do datové vrstvy, může to vést k problémům s výkonem a škálovatelností aplikace.
- **Špatná integrace s dalšími technologiemi: Pokud je aplikace vyvíjena s použitím třívrstvé architektury a zároveň se používají další technologie, může to vést k problémům s integrací, což může zpomalit vývoj a způsobit, že aplikace bude méně spolehlivá.**

## Vyber techstack-u

### Kontext

Vzhledem k požadavkům naší aplikace a zvolené dvouvrstvé architektuře jsme se rozhodli pro následující techstack:

- MariaDB – MariaDB byla vybrána jako databázová vrstva pro naši aplikaci. Je to open-source relační databáze, která je plně kompatibilní s MySQL příkazy (které jsou dnes standardem) a nabízí mnoho funkcí pro správu dat. MariaDB je také snadno škálovatelná, což je důležité pro budoucí rozšíření aplikace. Také proto že je dostupná na vše vývojovém serveru esotemp.vse.cz.
- PHP – PHP byl vybrán jako aplikační a uživatelská vrstva pro naší aplikaci. Je to jazyk, který je velmi populární pro vývoj webových aplikací. PHP umožňuje snadné spojení s databází a vytvoření webových stránek.

### Rizika

- Bezpečnost – Je důležité zajistit, aby byla naše aplikace chráněna proti různým typům útoků, jako jsou SQL injection a cross-site scripting (XSS). Musíme zajistit, aby byla naše aplikace správně konfigurována a aby byly použity správné techniky pro zabezpečení.
- Škálovatelnost – Pokud budeme potřebovat v budoucnu rozšířit aplikaci a zvýšit počet uživatelů, může být problémem škálovatelnost našeho technologického stacku. Musíme být připraveni na to, že budeme muset změnit náš technologický stack, aby bylo možné rozšířit aplikaci.
- Výkon – PHP může být pomalejší než jiné jazyky jako třeba Java

## Architektonické rozhodnutí a vysvětlení o vyberu laravel

### Kontext

Máme za úkol vyvinout webovou aplikaci s využitím třívrstvé architektury a spojení MariaDB jako databázové vrstvy a PHP jako aplikační a uživatelské vrstvy. Bylo již rozhodnuto, že použijeme PHP jako aplikační a uživatelské vrstvy.

### Rozhodnutí

Vzhledem k výhodám, které nabízí Laravel, jsme se rozhodli pro použití tohoto frameworku v rámci PHP pro vývoj naší webové aplikace. Mezi hlavní výhody Laravelu patří:

- Snadné použití – Laravel je jedním z nejvíce používaných a populárních PHP frameworků, které jsou k dispozici. Nabízí mnoho užitečných nástrojů pro vývoj webových aplikací a jeho syntaxe je velmi intuitivní a snadno pochopitelná.
- Vysoká produktivita – Laravel nabízí mnoho užitečných funkcí pro vývoj webových aplikací, jako jsou předpřipravené moduly, knihovny a nástroje pro automatizaci běžných úloh. Toto umožňuje vývojářům rychleji a efektivněji vytvářet aplikace.
- Bezpečnost – Laravel obsahuje mnoho bezpečnostních funkcí, které pomáhají chránit webové aplikace proti útokům, jako jsou CSRF a XSS útoky. Toto zajišťuje, že aplikace bude mít vyšší úroveň zabezpečení.
- Škálovatelnost – Laravel umožňuje snadno škálovat aplikace díky jeho modulárnímu návrhu a možnostem pro rozšíření aplikace o další funkce.
- Možnost využít Blade framework, který je standartně součástí Laravel

### Rizika

- Naučení – Pokud vývojáři neznají Laravel, může to vyžadovat určitou míru školení nebo času na osvojení si nových dovedností.
- Podpora – Laravel není podporován všemi hostingovými službami. Pokud chceme nasadit aplikaci na specifický hosting, musíme se ujistit, že tento hosting podporuje Laravel.
- Výkon – Laravel může být pomalejší než některé jiné PHP frameworky jako Symfony.

## Použití TailwindCSS pro stylování aplikace

### Kontext

Potřebujeme určit vhodný CSS framework pro vývoj naší webové aplikace.

### Rozhodnutí

Použijeme TailwindCSS jako náš hlavní CSS framework pro vývoj naší webové aplikace.

Důvody:

- Rychlý vývoj: TailwindCSS nám umožňuje rychle vytvářet UI prvky bez potřeby psaní vlastního CSS kódu. To nám umožňuje rychlejší vývoj a urychluje naši práci.
- Modularita: TailwindCSS je navržen tak, aby byl velmi modulární. To znamená, že můžeme snadno používat pouze potřebné části frameworku a snadno je přizpůsobovat našim potřebám.
- Jednoduchost použití: TailwindCSS je navržen tak, aby byl snadno použitelný pro vývojáře s různými úrovněmi zkušeností. Jeho srozumitelná dokumentace a jednoduchost použití znamenají, že můžeme snadno začít používat TailwindCSS i bez předchozí zkušenosti.

### Rizika

- Velikost souboru CSS: TailwindCSS sice umožňuje rychlý vývoj a jednoduchost použití, ale může také vést ke většímu souboru CSS, což může ovlivnit rychlost načítání naší webové aplikace.
- Potřeba učit se novým třídám: Použití TailwindCSS znamená učení se nových tříd a konceptů, což může být pro některé vývojáře obtížné a může vést k pomalejšímu vývoji.
- Omezená flexibilita: Použití TailwindCSS znamená, že jsme omezeni na použití jeho předdefinovaných tříd a stylů. Pokud potřebujeme implementovat vlastní styl nebo funkce, může to být složitější.

## Diagram komponent
![image](https://github.com/lukas-vit/czechuni/assets/71551100/85560b26-3ebd-4298-9a2f-efe3212efc10)


