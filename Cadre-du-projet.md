## Jeu de base :

Le jeu se joue sur un tableau de N x M cases (N et M sont des paramètres) rempli de jetons de couleur (chaque jeton a une couleur parmi J couleurs. J est aussi un paramètre). Le joueur dispose de K coups.

Le jeu de base se joue à un seul joueur. Le joueur joue tour à tour ses coups. Le jeu s’arrête lorsque il n’a plus de coups à jouer (il a joué ses K coups) ou qu’il ne peut plus jouer aucun coup valide.

Pour jouer, le joueur choisit une case du tableau et indique s’il veut déplacer son jeton vers le haut, le bas, la gauche ou la droite. Le jeton est alors échangé avec le jeton situé sur la case adjacente dans la direction indiquée (si la direction de mouvement est possible : quand le jeton est sur le bord, on ne peut pas aller vers l’extérieur du tableau). Le coup à jouer doit être valide.

Lorsque le pion est déplacé, le programme recalcule le plateau en éliminant les pièces de même couleurs qui sont alignés par 3, 4 ou 5 (horizontalement ou verticalement). Chaque type d’alignement donne un certain nombre de points (à vous de les définir).

Pour qu’un coup soit valide, il faut qu’il entraîne des disparitions de jetons.

Quand des pièces disparaissent, les pièces situées au-dessus tombent vers le bas du tableau pour remplir les cases libérées et les cases laissées libres en haut du tableau sont remplis par de nouveaux jetons avec des couleurs déterminées de manières aléatoires. Evidemment, quand les pièces tombent pour remplir les trous, de nouveaux alignements peuvent se produire ce qui conduit à de nouvelles disparitions de jetons et ainsi de suite. Le joueur pourra à nouveau jouer quand le plateau ne contiendra plus d’alignements de jetons, à condition bien sûr qu’il lui reste des coups à jouer ou qu’il y ait des coups possibles.

Pour plus de détails, voir le [[cahier des charges|Cahier-des-charges]].