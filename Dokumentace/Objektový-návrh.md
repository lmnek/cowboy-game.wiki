Celý kód stojí na těchto třech třídách:

- **AppControler**
- **Model**
- **View**

---

Třída **_AppControler_** dědí z třídy **Application** (_javafx_), tudíž se spouští jako první při zapnutí programu. V metodě start se děje následující:

Nejprve se načtou data o hře z Json souboru do třídy **JsonData**. Tyto data jsou následovně použity při inicializaci třídy **Model**. Následně se také se inicializuje třída **View**. Poté se nastaví veškeré event handlery na události z klávesnice a vytvoří se **CollisionManager**. Také je spuštěňo vlákno pro přehrávání zvuků. Nakonec se nastaví a je spuštěn **AnimationTimer** s tímto hlavním herním cyklem:

```java
public void handle(long now) {
    if (now - lastUpdate >= Settings.LOOP_INTERVAL) {
           view.render();
           collisionManager.handleCollisions();
           Model.getInstance().update();
           updateActiveProps();
           lastUpdate = now;
    }
}
```

**CollisionManager** pracuje s daty z třídy Model a má metody, které dokážou zjistit, zda nedošlo ke kolizi mezi nějakými herními objekty a zároveň může na tyto události reagovat (např. zastavit hráče).

V hlavním cyklu v metodě`updateActiveProps()` se také přenastaví každému hernímu objektu atribut _active_, který slouží jako indikátor, zda je objekt na momentálně viditelný na obrazovce. V závislosti na to dané objekty mohou reagovat - třeba tak, že se nebudou zbytečně vykreslovat.

Třída **KeysEventHandler** má metody, které se volají při stisku kláves -  _onKeyPressed, onKeyReleased, onKeyTyped._ V této třídě jsou definovány dané obslužné rutiny pro dané události.

---

<span dir="">Hlavním úkolem třídy </span>**_Model_**<span dir=""> je držet informace o stavu hry a ty v každém herním cykly obnovovat. Třída je implementována jako </span>_Singleton_<span dir="">. Při svojí inicializaci Model </span>načte data z **JsonData** a vytvoří objekty Player, Map a listy entit a propů. <span dir="">Tyto objekty uchovává třída Model jako kompozici.</span>

Při každém herním cyklu se zavolá metoda _Update()_, která aktualizuje stav všech objektů, o kterých drží data.

Hlavní třídou reprezentující herní objekt na obrazovce je **Prop**. Prop objekt obsahuje objekt typu **Sprite**, z kterého lze získat obrázek a souřadnice na herní ploše. Také lze z objektu typu Prop získat informace o jeho hitboxu, které jsou uložené ve třídě **HitboxInfo.** Tato třída slouží jako rodičovská třída pro téměř všechny další herní objekty.  

První třída dědící z Prop je **Entity**. Ta k vlastnostem Prop přidává ještě možnost mít životy a přidává další hitbox, který slouží pro soubojový systém. Z této třídy dědí nepřátelé jako **Void** nebo **Ghost** a také třída hlavního hráče **Player**. Player se stará o všechny věci související s hráčem a také má jako kompozici objekt **Inventory**. V inventáři se skladují jednotlivé itemy, kde každý má vlastní třídu a dědí z třídy **Item**. Pokud leží Item na zemi, tak k propojení třídy Prop a Item slouží třída **PropItem**. Při střílení se vytváří objekty typu **Bullet**, které zanikají pokud narazí do nějakého propu, entity nebo je mimo obrazovku.

**Map** má v sobě uložena data herní plochy, na které se hra bude odehrávat. Tato mapa se reprezentuje jako 2D pole třídy **Tile**.

---

**_View_** slouží k vykreslování hry na obrazovku. V konstruktoru se nastaví všechny potřebné grafické prvky, vypočte velikost obrazovky, pozice hráče a zobrazí se okno se hrou.

Každý herní cyklus se volá metoda _render()_, která postupně vykreslí viditelnou plochu na obrazovku. Nejprve všechny Tiles, které z mapy momentálně jdou vidět. Poté následují další entity a props.

S touto třídou se také pojí vykreslování životů a inventáře, což probíhá pomocí třídy **UI**. Ta má Stackpane nastavený nad Canvasem View, takže není potřeba vykreslit v každém herním ticku.

---

Ke každé této kategorii patří několik nezmíněných podpůrných tříd. Například pro práci s Assety:

- **AssetsUtils** - pomocné metody pro načítání a ukládání obrázků/souborů
- **Animation, PlayerAnimation** - enumy s animacemi
- **Sound** - enum se zvuky, které i dokáže přehrávat
- **StepSoundPlayer** - třída běžící na jiném vlákně starající se o zvuky chození hlavní postavy

---

<span dir="">Veškeré veřejné metody (kromě getterů a setterů) a třídy jsou popsány detailněji přímo v </span>**JavaDocu**<span dir=""> projektu.</span>

[Úvodní strana](Rozcestn%C3%ADk)