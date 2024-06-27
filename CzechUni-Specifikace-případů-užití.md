# Prototyp
[CzechUni_-_specifikace_případů_užití.docx](uploads/ee8f55c487e08cb214211b476a1d6f78/CzechUni_-_specifikace_případů_užití.docx)

# CzechUni
CZECH UNI

WEBOVÁ APLIKACE PRO ZAHRANIČNÍ STUDENTY

# Úvod

## Účel

Účelem tohoto dokumentu je zobrazit model případů užití a seznam případů užití s jejich krátkým popisem.

## Rozsah

Rozsah tohoto dokumentu je v pouze v rámci projektu vývoje webové aplikace CzechUni..

## Definice a zkratky

[Slovník pojmů](https://github.com/lukas-vit/czechuni/wiki/CzechUni-Slovn%C3%ADk-pojm%C5%AF)

## Odkazy

[Zadání projektu](https://github.com/lukas-vit/czechuni/wiki/CzechUni-Zad%C3%A1n%C3%AD)
[Seznam obrazovek](https://github.com/lukas-vit/czechuni/wiki/Seznam-obrazovek)

## Typy uživatelů

| Typ uživatele | Základní oprávnění |
| --- | --- |
| Neregistrovaný uživatel | Může si prohlížet stránky CzechUni v omezeném rozsahu, může se registrovat, může vyplnit kontaktní formulář |
| Registrovaný uživatel | Může si prohlížet stránky CzechUni v plném rozsahu, může si spravovat profil, může vyplnit kontaktní formulář, může se přihlásit na studijní program |
| Správce vysoké školy | Může spravovat profil své vysoké školy a spravovat její studijní programy, Může si prohlížet stránky CzechUni v plném rozsahu, může si spravovat profil |
| Správce studijních programů | Může spravovat profily vysokých škol a spravovat jejich studijní programy, může si prohlížet stránky CzechUni v plném rozsahu, může si spravovat profil |
| Administrátor | Může spravovat profily vysokých škol a spravovat jejich studijní programy, může si prohlížet stránky CzechUni v plném rozsahu, může si spravovat profil, může spravovat číselníky, uživatele a zakládat nové profily vysokých škol |

## Globální Use Case
![General_Use_case-Stránka-1 drawio (1)](https://github.com/lukas-vit/czechuni/assets/126244526/ea63b72f-558d-4a98-98c1-266ac4b94336)

# Seznam případů užití

| **ID** | **Název** |
| --- | --- |
| UC1 | [Registrace uživatele](https://github.com/lukas-vit/czechuni/wiki/UC1-%E2%80%90-Registrace-u%C5%BEivatele) |
| UC2 | [Prohlížení katalogu studijních programů](https://github.com/lukas-vit/czechuni/wiki/UC2-%E2%80%90-Prohl%C3%AD%C5%BEen%C3%AD-katalogu-studijn%C3%ADch-program%C5%AF) |
| UC3 | [Zobrazení detailu studijního programu](https://github.com/lukas-vit/czechuni/wiki/UC3-%E2%80%90-Zobrazen%C3%AD-detailu-studijn%C3%ADho-programu) |
| UC4 | [Zobrazení profilu vysoké školy ](https://github.com/lukas-vit/czechuni/wiki/UC4-%E2%80%90-Zobrazen%C3%AD-profilu-vysok%C3%A9-%C5%A1koly) |
| UC5 | [Přihlášení do aplikace](https://github.com/lukas-vit/czechuni/wiki/UC5-%E2%80%90-P%C5%99ihl%C3%A1%C5%A1en%C3%AD-do-aplikace) |
| UC6 | [Správa uživatelského profilu](https://github.com/lukas-vit/czechuni/wiki/UC6-%E2%80%90-Spr%C3%A1va-u%C5%BEivatelsk%C3%A9ho-profilu) |
| UC7 | [Založení, vyplnění, editace a dokončení přihlášky a doplňkových služeb](https://github.com/lukas-vit/czechuni/wiki/UC7-%E2%80%90-Zalo%C5%BEen%C3%AD,-vypln%C4%9Bn%C3%AD,-editace-a-dokon%C4%8Den%C3%AD-p%C5%99ihl%C3%A1%C5%A1ky-a-dopl%C5%88kov%C3%BDch-slu%C5%BEeb) |
| UC8 | [Vyplnění kontaktního formuláře "Contact Us"](https://github.com/lukas-vit/czechuni/wiki/UC8-%E2%80%90-Vypln%C4%9Bn%C3%AD-kontaktn%C3%ADho-formul%C3%A1%C5%99e-%22Contact-Us%22) |
| UC9 | [Zobrazení stránky "About Us"](https://github.com/lukas-vit/czechuni/wiki/UC9-%E2%80%90-Zobrazen%C3%AD-str%C3%A1nky-%E2%80%9CAbout-Us%E2%80%9D) |
| UC10 | [Zobrazení stránky "Study in Czechia"](https://github.com/lukas-vit/czechuni/wiki/UC10-%E2%80%90-Zobrazen%C3%AD-str%C3%A1nky-%22Study-in-Czechia%22) |
| UC11 | [Zobrazení stránky "Terms and Conditions"](https://github.com/lukas-vit/czechuni/wiki/UC11-%E2%80%90-Zobrazen%C3%AD-str%C3%A1nky-%22Terms-and-Conditions%22) |
| UC12 | [Zobrazení stránky "Privacy Policy"](https://github.com/lukas-vit/czechuni/wiki/UC12-%E2%80%90-Zobrazen%C3%AD-str%C3%A1nky-%22Privacy-Policy%22) |
| UC13 | [Správa doplňkových služeb](https://github.com/lukas-vit/czechuni/wiki/UC13-%E2%80%90-Spr%C3%A1va-dopl%C5%88kov%C3%BDch-slu%C5%BEeb) |
| UC14 | [Založení profilu vysoké školy](https://github.com/lukas-vit/czechuni/wiki/UC14-%E2%80%90-Zalo%C5%BEen%C3%AD-profilu-vysok%C3%A9-%C5%A1koly) |
| UC15 | [Správa profilu vysoké školy](https://github.com/lukas-vit/czechuni/wiki/UC15-%E2%80%90-Spr%C3%A1va-profilu-vysok%C3%A9-%C5%A1koly) |
| UC16 | [Zaktivnění/zneaktivnění profilu vysoké školy](https://github.com/lukas-vit/czechuni/wiki/UC16-%E2%80%90-Zaktivn%C4%9Bn%C3%AD-zneaktivn%C4%9Bn%C3%AD-profilu-vysok%C3%A9-%C5%A1koly) |
| UC17 | [Založení studijního programu](https://github.com/lukas-vit/czechuni/wiki/UC17-%E2%80%90-Zalo%C5%BEen%C3%AD-studijn%C3%ADho-programu) |
| UC18 | [Správa studijního programu](https://github.com/lukas-vit/czechuni/wiki/UC18-%E2%80%90-Spr%C3%A1va-studijn%C3%ADho-programu) |
| UC19 | [Zaktivnění/zneaktivnění studijního programu](https://github.com/lukas-vit/czechuni/wiki/UC19-%E2%80%90-Zaktivn%C4%9Bn%C3%AD-zneaktivn%C4%9Bn%C3%AD-studijn%C3%ADho-programu) |
| UC20 | [Přiřazení role a správa profilu správce vysoké školy a správce studijních programů](https://github.com/lukas-vit/czechuni/wiki/UC20-%E2%80%90-P%C5%99i%C5%99azen%C3%AD-role-a-spr%C3%A1va-profilu-spr%C3%A1vce-vysok%C3%A9-%C5%A1koly-a-spr%C3%A1vce-studijn%C3%ADch-program%C5%AF) |
| UC21 | [Správa uživatelského profilu administrátorem](https://github.com/lukas-vit/czechuni/wiki/UC21-%E2%80%90-Spr%C3%A1va-u%C5%BEivatelsk%C3%A9ho-profilu-administr%C3%A1torem) |
| UC22 | [Správa přihlášek](https://github.com/lukas-vit/czechuni/wiki/UC22-%E2%80%90-Spr%C3%A1va-p%C5%99ihl%C3%A1%C5%A1ek) |
| UC23 | [Zobrazení aplikace v jazyce čínština](https://github.com/lukas-vit/czechuni/wiki/UC23-%E2%80%90-Zobrazen%C3%AD-aplikace-v-jazyce-%C4%8D%C3%ADn%C5%A1tina) |
| UC24 | [Správa číselníku národností](https://github.com/lukas-vit/czechuni/wiki/UC24-%E2%80%90-Spr%C3%A1va-%C4%8D%C3%ADseln%C3%ADku-n%C3%A1rodnost%C3%AD) |
| UC25 | [Správa číselníku jazyků](https://github.com/lukas-vit/czechuni/wiki/UC25-%E2%80%90-Spr%C3%A1va-%C4%8D%C3%ADseln%C3%ADku-jazyk%C5%AF) |
| UC26 | [Zobrazení stránky "How to Apply"](https://github.com/lukas-vit/czechuni/wiki/UC26-%E2%80%90-Zobrazen%C3%AD-str%C3%A1nky-%E2%80%9CHow-to-Apply%E2%80%9D) |
| UC27 | [Odstranění studijního programu](https://github.com/lukas-vit/czechuni/wiki/UC27-%E2%80%90-Odstran%C4%9Bn%C3%AD-studijn%C3%ADho-programu) |
| UC28 | [Správa povinných příloh](https://github.com/lukas-vit/czechuni/wiki/UC28-%E2%80%90-Spr%C3%A1va-povinn%C3%BDch-p%C5%99%C3%ADloh) |
| UC29 | [Správa zaměření studijního programu](https://github.com/lukas-vit/czechuni/wiki/UC29-%E2%80%90-Spr%C3%A1va-zam%C4%9B%C5%99en%C3%AD-studijn%C3%ADho-programu) |
| UC30 | [Odstranění uživatelského profilu](https://github.com/lukas-vit/czechuni/wiki/UC30-%E2%80%90-Odstran%C4%9Bn%C3%AD-u%C5%BEivatelsk%C3%A9ho-profilu) |
| UC31 | [Smazání uživatelského profilu registrovaným uživatelem](https://github.com/lukas-vit/czechuni/wiki/UC31-%E2%80%90-Smaz%C3%A1n%C3%AD-u%C5%BEivatelsk%C3%A9ho-profilu-registrovan%C3%BDm-u%C5%BEivatelem)