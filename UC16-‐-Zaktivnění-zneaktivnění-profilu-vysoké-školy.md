**Název případu užití**

Zaktivnění/zneaktivnění profilu vysoké školy

**Identifikace případu užití**

UC16

**Identifikace obrazovek, které se vztahují k případu užití**

Administration, Administration – Universities

**Cíl případu užití**

Umožnit administrátorovi zneaktivnit/zaktivnit profil vysoké školy.   

**Primární aktér(ři)**

Administrátor

**Pomocný aktér(ři)**

**Vstupní podmínky**

Aktér se nachází na jakékoliv obrazovce v administrátorské sekci Administration.   

**Výstupní podmínky**

Zaktivněný/Zneaktivněný profil vysoké školy.


**Základní scénář**

<table><tbody><tr><th><p>Krok</p></th><th><p>Role</p></th><th><p>Akce</p></th></tr><tr><td><p>1</p></td><td><p>Aktér</p></td><td><p>Klikne na tlačítko “Universities” v levém menu.</p></td></tr><tr><td><p>2</p></td><td><p>Systém</p></td><td><p>Zobrazí obrazovku “Administration – Universities”, kde je seznam všech vysokých škol.</p></td></tr><tr><td><p>3</p></td><td><p>Aktér</p></td><td><p>Klikne na tlačítko “DISABLE”/”ENABLE” u vysoké školy, kterou chce zaktivnit/zneaktivnit.</p></td></tr><tr><td><p>4</p></td><td><p>Systém</p></td><td><p>Uloží možnost uživatele, zaktivní/zneaktivní profil vysoké školy.<br>Zobrazí stránku “Administration – Universities”, kde je zašktrnutý nebo nezaškrtnutý checkbox ve sloupci “IS ACTIVE”.</p><ul><li>Zneaktivnil-li se profil vysoké školy zneaktivnili se i její programy.</li><li>Aktivoval-li uživatel profil vysoké školy, její programy se neaktivovali.</li></ul><p>Zobrazí hlášku o úspěšném provedení operace.</p><ul><li>Aktivoval-li uživatel profil zobrazí se hláška: University enabled successfully, but its programmes are still disabled.</li><li>Zneaktivnil-li uživatel profil zobrazí se hláška: University and all its programmes disabled successfully.</li></ul></td></tr></tbody></table>