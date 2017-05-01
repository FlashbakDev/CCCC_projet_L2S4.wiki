## Fonctionnalités du jeu.

Au début d’une partie, le tableau est rempli aléatoirement par des jetons.

- Le tableau ne doit pas contenir de combinaison de 3, 4 ou 5 pions de même couleurs alignés verticalement ou horizontalement.
- Le tableau de départ doit permettre au moins un coup valide.

Votre jeu doit gérer 4 options minimum ( en plus de ce qui est décrit précédemment )parmi celles listées ci-dessous (mais rien ne vous interdit d’en implémenter plus) :

1. [[Pions Spéciaux|Pions-Spéciaux]]

    * En plus de faire disparaître les pions, un alignement de 4 pions de même couleur fait apparaître un pion spécial de cette couleur qui lorsqu’il est lui-même aligné avec 3, 4 ou 5 pions de sa couleur, va faire disparaître (aléatoirement) tous les pions verticalement ou horizontalement (en donnant des points évidemment).
    * En plus de faire disparaître les pions, un alignement de 5 pions de même couleur fait apparaître un pion spécial qui, si on le déplace sur un pion de couleur X ou qu’un pion de couleur X est déplacé sur lui, fait disparaître tous les pions de couleur X du plateau en donnant des points évidemment).

1. [[Alignements|Alignements]]

    * Alignements diagonaux : En plus de considérer les alignements horizontaux et verticaux, les alignements diagonaux de 3, 4 ou 5 jetons sont pris en compte.
    * Alignements spéciaux : On considère des alignements de pions en différentes formes comme en carré, en coude, ... A vous de choisir ce que vous voulez faire comme action particulière dans ce cas.
    * Déblocage : Au lieu de finir le jeu lorsque le joueur ne peut plus jouer, on autorise des coups qui autrement ne serait pas valides (avec une pénalité en points), ou bien on réorganise le plateau pour arriver à une configuration avec des coups valides.

1. [[Plateaux Spéciaux|Plateaux-Spéciaux]]

    * Plateau surprise : On propose des plateaux spéciaux avec des trous ou des cases spéciales (avec des bombes cachées, des pièges ou des surprises).
    * Plateau torique : il n’y a pas de bords mais lorsque l’on sort à gauche on revient à droite et vice-versa, et lorsque l’on sort en bas, on revient en-haut et vice-versa. Les alignements se font bien sûr aussi comme cela.
    * Missions spéciales : On peut envisager un jeu où il ne s’agit pas de jouer K coups mais de remplir une mission en un minimum de coups. Cela suppose des plateaux particuliers bien sûr.

1. [[Sauvegarde|Sauvegarde]]

    * Sauvegarde / Chargement de partie avec gestion des meilleurs scores.
    * Reprise du jeu : Reprise d’une partie, sauvegardée avant la fin.

1. [[Aide|Aide]]

    * Coups possibles : Une aide est disponible afin d’indiquer tous les coups possibles entrainant des disparitions de jetons.
    * Revenir en arrière : Revenir d’un coup en arrière.
    * Meilleur coup : Une aide proposant un meilleur coup (à vous de définir la notion de « meilleur »).

1. [[Multi-joueur|Multi-joueur]]

    * Jeu à deux joueurs (voire plus), le but étant de gagner plus de points que l’adversaire.
    * Chacun sa couleur : Chaque joueur se voit attribuer une couleur qui lui apporte des avantages, mais si sa couleur disparaît, le joueur a perdu.

1. [[Cartes|Cartes]]

     * Gestion de cartes spéciales : que ce soit en mode 1 ou 2 joueurs, le jeu intègre des cartes spéciales qui ont des actions (par exemple, faire disparaître une ligne, une colonne ou un jeton, créer un trou dans le plateau, changer la couleur d’un jeton…). Les joueurs pourront jouer leurs cartes, et éventuellement en piocher de nouvelles …

1. [[Proposez…|Propositions]]

    * vous avez une idée originale et vous voulez la proposer. Parlez-en avec nous.
        Si vous souhaitez aller un peu plus loin (rien de ce qui suit n’est requis pour le projet)
        - Gestion graphique (affichage du plateau hors alpha-numérique),
        - jouer à distance entre deux ordinateurs,
        - jouer contre l’ordinateur (avec si possible un ordinateur qui ne joue pas de manière trop mauvaise, ….).