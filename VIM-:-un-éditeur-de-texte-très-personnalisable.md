**VIM** est un éditeur de texte que l'on peut facilement installer sur des systèmes UNIX mais aussi sur Windows.

Sa particularité est qu'il est **très personnalisable**, à tel point que l'on p
eut **construire un outil de développement (IDE)**.

VIM décline ses fonctionnalités à l'aide de ***combinaisons de touches***. Fonctionnant à l'origine *sans souris*, il est nécessaire à l'utilisateur de connaître une suite de combinaisons pour **naviguer dans son code**.

## Les combinaisons de base

### Pour naviguer

| Combinaison  | Signification |
| ------------- | ------------- |
| <kbd>:</kbd> | Exécution d'une commande : fournit un interpréteur pour exécuter des commandes
| <kbd>h</kbd> | Reculer le curseur (le bouger à gauche) |
| <kbd>l</kbd> | Avancer le curseur (le bouger à droite) |
| <kbd>j</kbd> | Descendre le curseur |
| <kbd>k</kbd> | Remonter le curseur |
| <kbd>w</kbd> | Avancer au prochain **mot** |
| <kbd>e</kbd> | Avancer le curseur **à la fin du mot**

### Pour manipuler les lignes

| Combinaison  | Signification |
| ------------- | ------------- |
| <kbd>i</kbd> | Mode insertion : démarre le mode d'insertion (pour écrire), l'écriture **commencera à gauche**|
| <kbd>a</kbd> | Mode insertion : démarre le mode d'insertion (pour écrire), l'écriture **commencera à droite, utile pour poursuivre un mot**|
| <kbd>v</kbd>  | Mode visuel : sélectionne plusieurs blocs |
| <kbd>SHIFT</kbd> + <kbd>v</kbd> | Mode visuel avec ligne : sélectionne plusieurs blocs de lignes |
| <kbd>d</kbd> + <kbd>d</kbd> | Suppression de la ligne actuelle |
| <kbd>d</kbd> + x + <kbd>j</kbd> | Suppression de la ligne actuelle, avec **les x lignes suivantes** |
| <kbd>d</kbd> + <kbd>w</kbd> | Suppression **d'un mot** |
| <kbd>d</kbd> + x + <kbd>w</kbd> | Suppression **de *x* mots** |
| <kbd>u</kbd> | *Undo* : revenir à l'action précédente |
| <kbd>CTRL</kbd> + <kbd>R</kbd> | *Redo* : revenir à l'action suivante |


