##Fonctionnalités du jeu.

Au début d’une partie, le tableau est rempli aléatoirement par des jetons.

- Le tableau ne doit pas contenir de combinaison de 3, 4 ou 5 pions de même couleurs alignés verticalement ou horizontalement.
- Le tableau de départ doit permettre au moins un coup valide.

Votre jeu doit gérer 4 options minimum ( en plus de ce qui est décrit précédemment )parmi celles listées ci-dessous (mais rien ne vous interdit d’en implémenter plus) :

1. Pions Spéciaux

    * En plus de faire disparaître les pions, un alignement de 4 pions de même couleur fait apparaître un pion spécial de cette couleur qui lorsqu’il est lui-même aligné avec 3, 4 ou 5 pions de sa couleur, va faire disparaître (aléatoirement) tous les pions verticalement ou horizontalement (en donnant des points évidemment).
    * En plus de faire disparaître les pions, un alignement de 5 pions de même couleur fait apparaître un pion spécial qui, si on le déplace sur un pion de couleur X ou qu’un pion de couleur X est déplacé sur lui, fait disparaître tous les pions de couleur X du plateau en donnant des points évidemment).

2. Alignements

    * Alignements diagonaux : En plus de considérer les alignements horizontaux et verticaux, les alignements diagonaux de 3, 4 ou 5 jetons sont pris en compte.
    * Alignements spéciaux : On considère des alignements de pions en différentes formes comme en carré, en coude, ... A vous de choisir ce que vous voulez faire comme action particulière dans ce cas.
    * Déblocage : Au lieu de finir le jeu lorsque le joueur ne peut plus jouer, on autorise des coups qui autrement ne serait pas valides (avec une pénalité en points), ou bien on réorganise le plateau pour arriver à une configuration avec des coups valides.