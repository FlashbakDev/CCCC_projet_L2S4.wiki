> * Sauvegarde / Chargement de partie avec gestion des meilleurs scores.

[WIP] Un fichier joueur.info contiendra toute les information sur le joueur et ce qu'il à accomplie dans le jeu ( meilleur score, missions effectué, nombre de coups moyen etc ... ).

Des fichiers nomDuPuzzle.puz contiendrons divers puzzles pouvant être chargés et joués directement. Il sera aussi possible de créer des puzzles et de les enregistrer sous ce format.

exemple :

```txt
10 10
1 6
6 6    6 6    6 6    6 6    6 6    6 6    6 6    6 6    6 6    6 6    
6 6    6 6    6 6    6 6    6 6    6 6    6 6    6 6    6 6    6 6    
6 6    6 6    6 6    6 6    6 6    6 6    6 6    6 6    6 6    6 6    
6 6    6 6    6 6    6 6    6 6    6 6    6 6    6 6    6 6    6 6    
6 6    6 6    6 6    6 6    6 6    6 6    6 6    6 6    6 6    6 6    
6 6    6 6    6 6    6 6    6 6    6 6    6 6    6 6    6 6    6 6    
6 6    6 6    6 6    5 6    5 6    5 6    6 6    6 6    6 6    6 6    
6 6    6 6    6 6    6 6    6 6    6 6    6 6    6 6    6 6    6 6    
6 6    6 6    6 6    6 6    0 1    0 0    6 6    6 6    6 6    6 6    
6 6    6 6    6 6    0 0    0 0    0 1    0 1    6 6    6 6    6 6    
```

> * Reprise du jeu : Reprise d’une partie, sauvegardée avant la fin.

Cette option ne sera pas mise en place car les parties étant courtes ( nombre de coups limité / objectifs directs ), le joueur aura plus tendance à recommencer qu'a sauvegarder / reprendre sa partie.