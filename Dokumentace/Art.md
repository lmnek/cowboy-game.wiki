# Vizuální stránka
Rozhodl jsem se pro hru, která bude mít estetiku pouště na divokém západu. Hra je 2D _pixelartová_ s pohled _top-down_. Herní plocha je rozdělená na _tiles_, na kterých jsou nezávisle položené další _props_ a pohybují se na ní _entities_ (hlavní postava, nepřátelé). Jeden tile je velikosti **16x16** pixelů. 

Vytvořil jsem několik různých pixelartových assetů a animací pomocí programu [Asesprite](https://www.aseprite.org/).

<details><summary>Player</summary>
Hráč má animace do čtyř směrů ve dvou variantách - bez/se zbraní. Pokud hráč během hry sebere klobouk, tak ten se následně renderuje na jeho hlavu. Přímo v kódu lze nastavit rychlost každé animace.


![player_forward](uploads/6c855ac9cbc244f6a611c285b83c38bf/player_forward.gif)
![player_left](uploads/0ee1d6d0370340cf83508f1a1c86f6cb/player_left.gif)
![player_backwards](uploads/fd29356da3fe09b9270eea292510f41d/player_backwards.gif)
</details>
<details><summary>Tiles</summary>
Celou mapu lze poskládat z následujícího Tilesetu:
![tiles_](uploads/e548390d542b13111c0ec0956f185bb5/tiles_.png)&nbsp;&nbsp;
</details>
<details><summary>Items</summary>
![intems_](uploads/b28bc8181c3b3ec1b37ba9010fcd92f1/intems_.png)
</details>
<details><summary>Props</summary>
![props](uploads/b3a79bcab24e4199d6e4f3442c66f772/props.png)
</details>
<details><summary>Entities</summary>
![ghost](uploads/9b2c4a2bf916665bdd157b4db5c526ca/ghost.png)
![void_open](uploads/5c1085a06fe7042469bf6582b2ff3524/void_open.gif)
![void](uploads/f46bd1d8c16aa32a5f506f00df2da866/void.gif)
</details>


# Audio VFX
Zvuky, které jsem použil, jsou ze stránek:
* https://freesound.org/
* https://opengameart.org/
---
[Úvodní stránka](Rozcestník)