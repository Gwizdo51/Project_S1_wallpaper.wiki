# WallPainter - Manuel utilisateur

**WallPainter** est un logiciel en ligne de commande permettant de calculer les matières premières à commander pour un projet de pose de papier peint.

Il prend en compte :
- l'utilisation d'un nombre arbitraire de différents **types de papiers peints**, avec ou sans motifs ;
- la présence d'**obstacles** (portes, fenêtres, etc) sur les murs ;
- les murs à **pans coupés** ;
- un éventuel **conditionnement** de la colle en **pot** ;
- l'**alignement** des motifs d'un mur à l'autre, lorsqu'ils sont adjacents ;
- la réutilisation des **chutes** ;
- l'**affichage** et l'**enregistrement** du résultat dans un fichier.

Lors de l'exécution, le programme demande à l'utilisateur d'entrer :
1. les dimensions des différents types de papiers peints,
2. les dimensions des différents murs à tapisser et les positions et dimensions de leurs éventuels obstacles,
3. et le volume de conditionnement de la colle,

A la fin, le programme affiche comme résultats :
1. la quantité de rouleaux à commander par type de papier peint,
2. le volume de colle nécessaire et éventuellement le nombre de pots de colle.

# Données à préparer

Cette section définit les informations à préparer en amont pour pouvoir utiliser le programme.

Les unités utilisées sont :
- le **mètre** pour la distance,
- le **litre** pour le volume.

## Dimensions relatives aux papiers peints

Pour chaque type de papier peint nécessaire, le logiciel demandera :
- la **largeur** du rouleau,
- la **longueur** du rouleau déroulé,
- la **longueur du motif**, lorsqu'il y a lieu.

## Dimensions relatives aux murs

### Murs

Les murs sont modélisés par des rectangles.

Pour chaque mur, le logiciel demandera la **largeur** et la **hauteur** maximale du mur.

![schema_murs](https://github.com/Gwizdo51/Project_S1_wallpaper/assets/77467782/026b24f4-9de7-4ae0-b5df-2e4f42f1b29e)

---

### Pans coupés

Les pans coupés sont modélisés par des triangles, en haut à gauche et/ou à droite du mur.

Si le mur a des pans coupés, le logiciel demandera la **hauteur** et la **largeur** de chaque pan coupé (gauche et/ou droit).

![schema_pan_gauche](https://github.com/Gwizdo51/Project_S1_wallpaper/assets/77467782/5ef0b5a8-0500-4f1c-860f-53604475e29e)

![schema_pan_droit](https://github.com/Gwizdo51/Project_S1_wallpaper/assets/77467782/329c10e2-1e3c-41c4-b9ed-4624fa13d463)

---

### Obstacles

Les obstacles sont modélisés par des rectangles, de position et hauteur arbitraires.

Si le mur a des obstacles, le logiciel demandera pour chaque obstacle :
- la distance de son "**origine**" (le coin en bas à gauche du rectangle de l'obstacle) par rapport à l'"**origine**" du mur (le coin en bas à gauche du rectangle du mur), i.e. :
    - la distance du bord gauche de l'obstacle par rapport au bord gauche du mur (**X**),
    - la distance du bas de l'obstacle par rapport au sol (**Y**),
- la **hauteur** et la **largeur** du rectangle de l'obstacle.

![schema_osbtacles](https://github.com/Gwizdo51/Project_S1_wallpaper/assets/77467782/13f347af-aaab-45e3-b212-c090d52226b7)

---

### Colle

Si la colle est conditionnée en pots, l'utilisateur peut entrer le volume de colle par pot.

---

# Installation

- Télécharger la dernière version du programme (cf. [Releases](https://github.com/Gwizdo51/Project_S1_wallpaper/releases))
- Placer le programme dans le dossier de votre choix (les fichiers résultats seront enregistrés dans ce dossier)

# Exécution du programme

Pour ouvrir l'application, il vous suffira simplement d'exécuter le programme en double-cliquant dessus [wallpainter.exe].

![Logo application](https://github.com/Gwizdo51/Project_S1_wallpaper/assets/136324720/f201481c-4d7e-4c1d-a4f2-37f49a10ee42)

---

## 2. Inventaire Papier peint :

* ### Nombre de papiers peints
Ici vous allez rentrer le nombre de types de papier peint différents, cela vous fera donc répéter la procédure autant de fois qu'il y'a de types de papier peint.

* ### Dimension rouleaux papiers peints
Ici vous allez rentrer la largeur et la longueur du rouleau de papier peint.

* ### Motif
Si votre rouleau possède des motifs, il vous faudra presser alors la touche [O] de votre clavier et ainsi y rentrer la dimension du motif.
Au cas contraire, pressez la touche [N] de votre clavier et passer au rouleau suivant ou alors à l'étape suivante.

* ### Exemple :
Voici un exemple avec des valeurs aléatoires de ce que vous devriez obtenir.

![image](https://github.com/Gwizdo51/Project_S1_wallpaper/assets/136324720/68c498c8-4c3d-44b7-b705-692d11520c7f)

---

## 3. Pièces et murs : 

* ### Nombre de pièces à tapisser
Ici vous allez rentrer le nombre de pièces à tapisser, cela vous fera donc répéter la procédure autant de fois qu'il y'a de pièces.

* ### Nombre de murs à tapisser dans la pièce n*
Ici vous allez rentrer le nombre de mur à tapisser dans la pièce où vous vous trouvez, cela vous fera donc répéter la procédure autant de fois qu'il y'a de mur à tapisser dans cette pièce. Pour pouvoir aligner les motifs d'un mur adjacent à l'autre, les murs d'une même pièce doivent être entrés dans le sens des aiguilles d'une montre. Rentrez ensuite la largeur et la longueur de ce dernier.

* ### Nombre pans coupés sur le mur à tapisser dans la pièce n*
Ici, si votre pièce possède des pans coupés, pressez la touche [O] de votre clavier, une fois la touche pressée, vous allez rentrer le nombre de pans coupés sur le mur à tapisser dans la pièce où vous vous trouvez, cela vous fera donc répéter la procédure autant de fois qu'il y'a de pans coupés sur le mur à tapisser dans cette pièce.
Au cas contraire où votre mur ne possède pas de pans coupé pressez la touche [N] et passez à l'étape suivante.

> * ### Pans coupés n*
> Si votre pan coupé se situe à gauche il vous faudra donc presser la touche [G] de votre clavier, au cas contraire, pressez la touche [D] de votre clavier. Il vous faudra maintenant entrer la hauteur et la largeur de votre pan droit / gauche (suivant l'entrée précédente). 

* ### Nombre d'obstacles sur le mur à tapisser dans la pièce n*
Ici, si votre pièce possède des obstacles, pressez la touche [O] de votre clavier, une fois la touche pressée, vous allez rentrer le nombre d'obstacles sur le mur à tapisser dans la pièce où vous vous trouvez, cela vous fera donc répéter la procédure autant de fois qu'il y'a d'obstacles sur le mur à tapisser dans cette pièce.
Au cas contraire où votre mur ne possède pas de pan coupé pressez la touche [N] et passez à l'étape suivante.

> * ### L'obstacle n*
> Ici, vous allez rentrer la distance par rapport au sol, la distance de l'obstacle par rapport au coin gauche, la hauteur et la largeur de l'obstacle dont il est question.

* ### Exemple :
Voici un exemple avec des valeurs aléatoires de ce que vous devriez obtenir.

![exemple 2](https://github.com/Gwizdo51/Project_S1_wallpaper/assets/136324720/a19c612c-c7eb-4e55-bfd9-eb78caf84fa8)

---

## 4. Conditionnement Colle : 

* ### Si non conditionnée
Si la colle n'est pas conditionnée pressez la touche [N] de votre clavier, vous aurez donc plus rien à entrer dans cette partie.

* ### Si conditionnée
Si la colle est conditionnée pressez la touche [O] de votre clavier, vous aurez donc à entrer la valeur d'un des pots de colle en litre

* ### Exemple : 
Voici un exemple avec des valeurs aléatoires de ce que vous devriez obtenir.

![image](https://github.com/Gwizdo51/Project_S1_wallpaper/assets/136324720/a3d2a09c-4902-4144-b1bc-76130590f516)

---

## 5. Résultat :

* ### Affichage Résultat
Et voilà, vous avez terminé d'utiliser l'application, tous vos calculs se sont correctement passés.

* ### Exemple pour l'affichage du résultat sur l'application : 
Voici un exemple avec des valeurs aléatoires de ce que vous devriez obtenir.

![image](https://github.com/Gwizdo51/Project_S1_wallpaper/assets/136324720/1cf51fa5-c914-4851-b873-b57ef0360e23)

* ### Enregistrement Résultat
Vos résultats se sont enregistrés à l'endroit où vous avez exécuté l'application. Le fichier porte le nom de la date et l'heure à laquelle vous avez fini d'utiliser le programme. 

* ### Exemple pour l'affichage de l'enregistrement du résultat : 
Voici un exemple avec des valeurs aléatoires de ce que vous devriez obtenir dans l'enregistrement du résultat.

![image](https://github.com/Gwizdo51/Project_S1_wallpaper/assets/136324720/ceade09a-8ff6-4ae4-87c1-afabce529573)

![fichier résultat](https://github.com/Gwizdo51/Project_S1_wallpaper/assets/136324720/f2aa63b3-aa6d-4adc-a483-9f2f0fb02b34)
