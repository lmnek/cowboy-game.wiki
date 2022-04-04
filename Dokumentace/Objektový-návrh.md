Celý kód stojí na 3 hlavních třídách:
- **AppControler**
- **Model**
- **View**
---
Třída **AppControler** dědí třídu _Application_ z javafx a tudíž se spouští jako první při zapnutí programu. V metodě start se děje následující. Nejprve se načtou data o hře z JSON souboru do třídy _Data_. Tyto data jsou následovně použity při inicializaci třídy _Model_, z níž se inicializuje třída _View_. Poté se nastaví veškeré event handlery na události z klávesnice. Nakonec se nastaví a je spuštěn _AnimationTimer_ s tímto hlavním herním cyklem:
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
Ke každé této kategorii patří mnoho nezmíněných podpůrných tříd, s kterými ty hlavní interagují.

Veškeré veřejné metody a třídy jsou popsány přímo v **JavaDocu** projektu.

---
[Úvodní strana](Rozcestník)