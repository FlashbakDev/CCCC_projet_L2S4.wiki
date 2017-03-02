###Consignes###

> * En plus de faire disparaître les pions, un alignement de 4 pions de même couleur fait apparaître un pion spécial de cette couleur qui lorsque il est lui-même aligné avec 3, 4 ou 5 pions de sa couleur, va faire disparaître (aléatoirement) tous les pions verticalement ou horizontalement (en donnant des points évidemment).

Une ligne de 4 jetons ou plus aura une chance de faire apparaître aléatoirement sur l'un des jetons alignés un jeton spéciale de la couleur de la ligne : 

![Token_red_horizontal](https://github.com/FlashbakDev/CCCC_projet_L2S4/blob/master/CandyCrushCloneC/data/Token_red_horizontal.png)
![Token_red_vertical](https://github.com/FlashbakDev/CCCC_projet_L2S4/blob/master/CandyCrushCloneC/data/Token_red_vertical.png)
![Token_blue_horizontal](https://github.com/FlashbakDev/CCCC_projet_L2S4/blob/master/CandyCrushCloneC/data/Token_blue_horizontal.png)
![Token_blue_vertical](https://github.com/FlashbakDev/CCCC_projet_L2S4/blob/master/CandyCrushCloneC/data/Token_blue_vertical.png)
![Token_green_horizontal](https://github.com/FlashbakDev/CCCC_projet_L2S4/blob/master/CandyCrushCloneC/data/Token_green_horizontal.png)
![Token_green_vertical](https://github.com/FlashbakDev/CCCC_projet_L2S4/blob/master/CandyCrushCloneC/data/Token_green_vertical.png)
![TToken_yellow_horizontal](https://github.com/FlashbakDev/CCCC_projet_L2S4/blob/master/CandyCrushCloneC/data/Token_yellow_horizontal.png)
![Token_yellow_vertical](https://github.com/FlashbakDev/CCCC_projet_L2S4/blob/master/CandyCrushCloneC/data/Token_yellow_vertical.png)
![Token_orange_horizontal](https://github.com/FlashbakDev/CCCC_projet_L2S4/blob/master/CandyCrushCloneC/data/Token_orange_horizontal.png)
![Token_orange_vertical](https://github.com/FlashbakDev/CCCC_projet_L2S4/blob/master/CandyCrushCloneC/data/Token_orange_vertical.png)

Chacun de ces jetons laisse voir par l'orientation de ses rayures si il fera disparaître une ligne ou une colonne entière lors de son alignement avec des jetons de sa couleur de base.

> * En plus de faire disparaître les pions, un alignement de 5 pions de même couleur fait apparaître un pion spécial qui, si on le déplace sur un pion de couleur X ou qu’un pion de couleur X est déplacé sur lui, fait disparaître tous les pions de couleur X du plateau en donnant des points évidemment).

Une ligne de 5 jetons fera apparaître un jeton spéciale multicolore sur la case du milieu de la ligne : 

![Token_multi](https://github.com/FlashbakDev/CCCC_projet_L2S4/blob/master/CandyCrushCloneC/data/Token_multi.png)

Apres que ce pion ai été déplacé suite à la formation d'une ligne, il fera disparaître de la grille tout les jetons de la couleur du jeton qui été à cette place.