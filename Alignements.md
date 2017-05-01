>Alignements diagonaux : En plus de considérer les alignements horizontaux et verticaux, les alignements diagonaux de 3, 4 ou 5 jetons sont pris en compte.

On ne considérera pas les lignes diagonales, facilitant trop le jeu et n’apportant pas de nouvelles mécaniques intéressantes pour la complexité que ça apporte à celles déjà en place.

>Alignements spéciaux : On considère des alignements de pions en différentes formes comme en carré, en coude, ... A vous de choisir ce que vous voulez faire comme action particulière dans ce cas.

Les lignes coudé ferons apparaître un jeton spéciale multicolore à l'endroit de la coudée : 

![Token_red_bomb](https://github.com/FlashbakDev/CCCC_projet_L2S4/blob/master/CandyCrushCloneC/data/Tokens/Jewellery/Token_red_bomb.png)
![Token_blue_bomb](https://github.com/FlashbakDev/CCCC_projet_L2S4/blob/master/CandyCrushCloneC/data/Tokens/Jewellery/Token_blue_bomb.png)
![Token_green_bomb](https://github.com/FlashbakDev/CCCC_projet_L2S4/blob/master/CandyCrushCloneC/data/Tokens/Jewellery/Token_green_bomb.png)
![Token_yellow_bomb](https://github.com/FlashbakDev/CCCC_projet_L2S4/blob/master/CandyCrushCloneC/data/Tokens/Jewellery/Token_yellow_bomb.png)
![Token_purple_bomb](https://github.com/FlashbakDev/CCCC_projet_L2S4/blob/master/CandyCrushCloneC/data/Tokens/Jewellery/Token_purple_bomb.png)
![Token_orange_bomb](https://github.com/FlashbakDev/CCCC_projet_L2S4/blob/master/CandyCrushCloneC/data/Tokens/Jewellery/Token_orange_bomb.png)

Une ligne formé avec ces jetons ferons exploser un carré de 3x3.

Une ligne de 5 jetons fera apparaître un jeton multicolore au centre de la ligne :

![Token_multi](https://github.com/FlashbakDev/CCCC_projet_L2S4/blob/master/CandyCrushCloneC/data/Tokens/Jewellery/Token_multi.png)

Apres que ce pion ai été déplacé sur une couleur, il fera disparaître de la grille tout les jetons de la couleur du jeton qui était à cette place. 

>Déblocage : Au lieu de finir le jeu lorsque le joueur ne peut plus jouer, on autorise des coups qui autrement ne serait pas valides (avec une pénalité en points), ou bien on réorganise le plateau pour arriver à une configuration avec des coups valides.

Lorsque aucun coups n'est plus possible, le joueur aura quand même la possibilité de continuer à jouer en sacrifiant une partie de ses points contre un remaniement de la grille ( comme une nouvelle partie ). Cela permet au joueur de parier sur le fait qu'il pourra faire plus de points que ce qu'il a déjà.