# Jeu de devinette en Java

Petit jeu console : le programme tire un nombre entre 1 et 100, et le joueur essaie de le trouver. Après chaque proposition, le jeu indique si le nombre recherché est plus haut ou plus bas.

## Lancer le jeu

Avec un JDK installé, depuis la racine du dépôt :

```bash
javac -encoding UTF-8 -d out src/Game.java
java -cp out Game
```

Saisir un nombre à chaque tour, ou `n` pour quitter. Quand le nombre est trouvé, le programme affiche le total de tentatives et propose de rejouer (`y` ou `n`). Les messages du jeu sont en anglais.

La boucle de jeu, la lecture de la console et le tirage aléatoire se trouvent dans [src/Game.java](src/Game.java). Aucune dépendance externe.
