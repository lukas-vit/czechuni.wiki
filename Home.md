# **Tato stránka slouží jako rozcestník dokumentací projektu a webové aplikace CzechUni**

## Tým

| Pozice | Členové týmu |
| ------ | ------ |
| Projektový manažer | Lukáš Vít (+ Jan Veverka) |
| Analytik | Šimon Sajner (+ Radim Patočka)|
| Architekt | Jan Lampa |
| DB Specialista | Lukáš Vít |
| Programátoři | Jan Novák, Jan Lampa, Lukáš Vít (+ Pavel Dohnal) |

## Zadání

**[Zadání CzechUni](https://github.com/lukas-vit/czechuni/wiki/CzechUni-Zad%C3%A1n%C3%AD)**

## Návrh řešení
[Návrh aplikace v nástroji Figma](https://www.figma.com/file/QhWfzvU6CYFal00ASgbqM1/Czechuni?node-id=0%3A1&t=a1fBmY9OFIovC5Bp-1)

## Diagramy

### Logický databázový model
<img width="1116" alt="logical-final" src="https://github.com/lukas-vit/czechuni/assets/71551100/a23242ae-de28-4a7c-9685-68fce2eac181">

### Fyzický databázový model
<img width="1066" alt="relational-final" src="https://github.com/lukas-vit/czechuni/assets/71551100/e40580c8-c09b-430f-b107-9eb5bd6f62c6">

### Diagram komponent
![image](https://github.com/lukas-vit/czechuni/assets/71551100/f76b3f8e-e1be-4111-b701-6ad4a36a820e)

## Dokumentace

**[Vize](https://github.com/lukas-vit/czechuni/wiki/CzechUni-Vize)**

Obsah dokumentu:
- Vymezení problému
- Vymezení produktu
- Zúčastněné subjekty
- Uživatelské rozhraní
- Požadavky a funkce

**[Požadavky](https://github.com/lukas-vit/czechuni/wiki/CzechUni-Po%C5%BEadavky)**

Obsah dokumentu:
- Funkční požadavky
- Nefunkční požadavky
- Výkon
- Podpora
- Vzhled
- Rozložení
- Konzistence
- Komunikace s externími systémy
- Ostatní požadavky

**[Slovník pojmů](https://github.com/lukas-vit/czechuni/wiki/CzechUni-Slovn%C3%ADk-pojm%C5%AF)**

Obsah dokumentu:
- slovník pojmů přeložených z angličtiny do češtiny
- definice pojmů
- homonyma a synonyma

**[Specifikace případů užití](https://github.com/lukas-vit/czechuni/wiki/CzechUni-Specifikace-p%C5%99%C3%ADpad%C5%AF-u%C5%BEit%C3%AD)**

Obsah dokumentu:
- Globální use case diagram
- Specifikace případů užití neregistrovaného uživatele
- Specifikace případů užití registrovaného uživatele
- Specifikace případů užití správce studijních programů
- Specifikace případů užití administrátora aplikace

**[Detailní specifikace případů užití](https://github.com/lukas-vit/czechuni/wiki/CzechUni---Detailn%C3%AD-specifikace-p%C5%99%C3%ADpad%C5%AF-u%C5%BEit%C3%AD)**

Obsah dokumentu:
- Založení, vyplnění, editace a dokončení přihlášky a doplňkových služeb (Creation, filling, editing and sending of the application and additional services)
- Registrace uživatele (User registration)
- Přihlášení do aplikace (Login)
- Prohlížení katalogu studijních programů (Browsing the catalog of study programmes)
- Zobrazení detailu studijního programu (Displaying details of the study programme)
- Správa uživatelského profilu registrovaným uživatelem (User profile management by the registered user) 
- Vyplnění kontaktního formuláře Contact Us? (Filling out the Contact Us form)   

**[Popis architektury](https://github.com/lukas-vit/czechuni/wiki/CzechUni---Popis-architektury)**

Obsah dokumentu:
- Vyber třívrstvé architektury
- Vyber techstack-u
- Architektonické rozhodnutí a vysvětlení o vyberu laravel
- Použití TailwindCSS pro stylování aplikace
- Diagram

**[Plán projektu](https://github.com/lukas-vit/czechuni/wiki/CzechUni-Plan-projektu)**

Obsah dokumentu:
- časový harmonogram projektu
- soupis nástrojů, které jsou využity při implementaci aplikace
- dokumentace projektu (role, praktiky a nástroje) včetně dokumentace průběhu.

**[Plány iterací](https://github.com/lukas-vit/czechuni/wiki/CzechUni-Plan-iterace)**
- [Plán 0. iterace](https://github.com/lukas-vit/czechuni/wiki/Pl%C3%A1n-0.-iterace)
- [Plán 1. iterace](https://github.com/lukas-vit/czechuni/wiki/Pl%C3%A1n-1.-iterace)
- [Plán 2. iterace](https://github.com/lukas-vit/czechuni/wiki/Pl%C3%A1n-2.-iterace)
- [Plán 3. iterace](https://github.com/lukas-vit/czechuni/wiki/Pl%C3%A1n-3.-iterace)
- [Plán 4. iterace](https://github.com/lukas-vit/czechuni/wiki/Pl%C3%A1n-4.-iterace)
- [Plán 5. iterace](https://github.com/lukas-vit/czechuni/wiki/Pl%C3%A1n-5.-iterace)
- [Plán 6. iterace](https://github.com/lukas-vit/czechuni/wiki/Pl%C3%A1n-6.-iterace)
- [Plán 7. iterace](https://github.com/lukas-vit/czechuni/wiki/Pl%C3%A1n-7.-iterace)

**[Plán testů](https://github.com/lukas-vit/czechuni/wiki/CzechUni-Pl%C3%A1n-test%C5%AF)**

Obsah dokumentu:
- přístup k testům
- techniky a nástroje k testování
- rozřazení testů dle úrovně
- FURPS
- časový harmonogram testování
- akceptační kritéria

**[Testovací sada](https://github.com/lukas-vit/czechuni/wiki/CzechUni-Testovac%C3%AD-sada)**

Obsah dokumentu:
- Testování registrace uživatele 
- Testování přihlášení uživatele
- Testování prohlížení katalogu studijních programů
- Testování zobrazení detailu studijního programu
- Testování správy uživatelského profilu
- Testování podávání přihlášky
- Testování Contact us formuláře
- Testování použitelnosti 
- Testování spolehlivosti
- Testování výkonnosti 
- Testování podpory 
 

**[Záznam výsledků testů](https://github.com/lukas-vit/czechuni/wiki/CzechUni-Z%C3%A1znam-v%C3%BDsledk%C5%AF-test%C5%AF)**

Obsah dokumentu:
- Popis testů
- Výsledky testů
- Chyby 

**[Seznam obrazovek](https://github.com/lukas-vit/czechuni/wiki/CzechUni-Seznam-obrazovek)**