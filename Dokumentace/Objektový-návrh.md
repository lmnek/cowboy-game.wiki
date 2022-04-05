Celý kód stojí na 3 hlavních třídách:
- **AppControler**
- **Model**
- **View**
---
Třída **_AppControler_** dědí z třídy **Application** (_javafx_), tudíž se spouští jako první při zapnutí programu. V metodě start se děje následující:

Nejprve se načtou data o hře z JSON souboru do třídy **Data**. Tyto data jsou následovně použity při inicializaci třídy **Model**, z níž se inicializuje třída **View**. Poté se nastaví veškeré event handlery na události z klávesnice. Nakonec se nastaví a je spuštěn **AnimationTimer** s tímto hlavním herním cyklem:
```java
public void handle(long now) {
    if (now - lastUpdate >= Settings.LOOP_INTERVAL) {
        // Render and draw graphics
        view.render();
        // Set states
        model.update();
        lastUpdate = now;
    }
}
```
---
**TODO**: inicialiazace, update, ... až bude projekt hotový

Hlavním úkolem třídy **_Model_** je držet informace o stavu hry a ty v každém herním cykly obnovovat. Při svojí inicializaci Model získá instance hráče z třídy **Player** a založí novou mapu (**Map**), na které se hra bude odehrávat. Tyto objekty uchovává třída Model jako kompozici.

Při každém herním cyklu se zavolá metoda _Update()_, která aktualizuje stav všech objektů, o kterých drží data.

Z třídy **Entity** dědí všichni nepřátelé, hráč a případně NPC. 

PROPS, ITEMS, ...

Všechny tyto třídy mají objekt **Sprite**, z kterého lze získat obrázek a souřadnice na herní ploše.

---
**_View_** slouží  k vykreslování hry na obrazovku. V konstruktoru se nastaví všechny potřebné grafické prvky, vypočte velikost obrazovky, pozice hráče a zobrazí se okno se hrou.

Každý herní cyklus se volá metoda _render()_, která postupně vykreslí viditelnou plochu na obrazovku. Nejprve všechny Tiles, které z mapy momentálně jdou vidět. Poté následují další entity a props a nakonec invetář se životy.

S touto třídou se také pojí načítání grafických assetů, které probíhá při spuštění hry. 
K tomu existují třídy:
- **AssetUtils** - pomocné metody pro načítání obrázků/souborů
- **ImageAsset** - enum s obrázky
- **Animation** - enum s animacemi
- **Tile** - obrázek jednoho políčka na herní mapě
- **TileManager** - načítání Tilů a seřazení jich do struktury
---

Ke každé této kategorii patří mnoho nezmíněných podpůrných tříd, s kterými ty hlavní interagují.

Veškeré veřejné metody a třídy jsou popsány přímo v **JavaDocu** projektu.

---
[Úvodní strana](Rozcestník)