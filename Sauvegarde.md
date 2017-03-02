> * Sauvegarde / Chargement de partie avec gestion des meilleurs scores.

* Un fichier joueur.info contiendra toute les information sur le joueur et ce qu'il à accomplie dans le jeu ( meilleur score, missions effectué, nombre de coups moyen etc ... ).

```xml
<infos>
    <score1>xxx</score1>
    <score2>xxx</score2>
    <score3>xxx</score3>
    <nbAverageMove>xxx</nbAverageMove>
    <lastMissionsUnlock>xxx</lastMissionsUnlock>
</infos>
```

* des fichiers nomDeLaMission.mission contiendrons diverses mission pouvant être chargé et jouer directement. Il sera aussi possible de créer des missions et de les enregistrer sous ce format.

```xml
<mission>
    <width>xx</width>
    <height>xx</height>
    <nbMove>xx</nbMove>
    <tokens>x x x x x x x x x x x x x x x x x x x x x x x x x x x x x x x x x x x</tokens>
</mission>
```

> * Reprise du jeu : Reprise d’une partie, sauvegardée avant la fin.

Cette option ne sera pas mise en place car les parties étant courtes ( nombre de coups limité / objectifs directs ), le joueur aura plus tendance à recommencer qu'a sauvegarder / reprendre sa partie.