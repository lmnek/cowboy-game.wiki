## Konfigurace hry

Ve zdrojovém souboru **Settings** (cvut.gartnkry.control.Settings) lze změnit několik nastavení, které se mohou hodit v případě potřeby konfigurace hry. 

Důležité je zde nastavit správný název Json souboru uložené hry. 

Následuje nastavení levelů **loggeru** - konkrétně lze nastavit úrovně pro samotný logger, pro výpis do konzole a pro zápis do souboru. 

Pomocí volby **_SCALE_** je možné ovlivnit velikost celého herního okna (funguje jako jakýsi multiplier, kterým se zvětšují všechny assety). Hra si dokáže všechny velikosti už sama přepočítat a takto reagovat na změnu velikosti.

Hra se dá také přepnout do režimu zobrazování **hitboxů**:

![gameScreen2](uploads/2e3ab43a4ce94321adcc59af8f57e6db/gameScreen2.png)Červené hitboxy slouží pro zastavení hráče v pohybu. Modré pro soubojový systém - hráč i ostatní entity přes ně dostávají damage. Hitboxy tilů se nezobrazují, protože mají přímo nastaveno jako celé čtverce, zda mají hitbox.

Lze také upravovat hodnoty přímo týkající se gameplaye, jako je: rychlost hry, rychlost hráče, damage určitých objektů, velikost inventáře a další.

## Soubory

#### save.json

V kořenovém adresáři projektu se nachází Json soubor s uloženou hrou. V podstatě celá třída Model se při zapnutí hry načítá z vybraného souboru. Jsou zde uloženy pozice jednotlivých propů, entit a hráče. Také je zde nastaveno jaká mapa se má načíst a stav hráče v danou chvíli, včetně jeho inventáře. Po vypnutí aplikace se stav hry v danou chvíli do stejného souboru opět uloží. 

#### assets_data.json

Tento soubor je uložený přímo v _resources_ a je konfiguračním souborem pro nastavení určitých herních objektů.  Je zde více částí. Pro každý Tile je možné nastavit jeho kód, název souboru s assetem a zdali má hitbox. Pro entities a propy zde musí být vyplněny jejich hitboxy (pokud je mají). Soubor se načítá na začátku hry a bez něj není možné hru spustit, protože slouží k propojení více různých objektů.

#### map.csv

V _resources_ nalezneme složky s jednotlivými assety, jak grafickými, tak audio. Ve složce /_Map_ jsou jednotlivé mapy, z kterých se hra také načítá. Mapa je reprezentována CSV souborem, kde každé jedno políčko má kód daného _Tilu_ a jeho pozice odpovídá indexu v mapě po načtení. Je takto relativně lehké vytvářet větší mapy. Já jsem si dané soubory otevřel v Excelu a při tvorbě map jsem si políčka color-codoval pro lepší přehlednost:

 ![excel](uploads/fd4d45e16f1d5c37416037f54906148e/excel.png)

#### log

V kořenovém adresáři projektu je soubor log, do kterého logger vypisuje dle nastavené úrovně.

---

V projektu jsem také vytvořil **funkcionální test** za pomocí JUnit a TestFX, který zapne hru a otestuje základní herní mechaniky (pohyb, střelba, kolize, předměty).

---

[Zpět](Dokumentace/Manu%C3%A1l)