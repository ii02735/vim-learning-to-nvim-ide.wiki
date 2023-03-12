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

#### Insérer des lignes

| Combinaison  | Signification |
| ------------- | ------------- |
| <kbd>i</kbd> | Mode insertion (*prepend*) : démarre le mode d'insertion (pour écrire), l'écriture **commencera à gauche**|
| <kbd>a</kbd> | Mode insertion (*append*) : démarre le mode d'insertion (pour écrire), l'écriture **commencera à droite, utile pour poursuivre un mot**|
| <kbd>o</kbd> | Mode insertion (*new line*) : démarre le mode d'insertion sur **une nouvelle ligne**|

#### Sélectionner un ensemble de lignes

| Combinaison  | Signification |
| ------------- | ------------- |
| <kbd>v</kbd>  | Mode visuel : sélectionne plusieurs blocs |
| <kbd>SHIFT</kbd> + <kbd>v</kbd> | Mode visuel avec ligne : sélectionne plusieurs blocs de lignes |

#### Copier/Coller du contenu

| Combinaison  | Signification |
| ------------- | ------------- |
| <kbd>y</kbd> | **Copier** |
| <kbd>y</kbd> + x | **Copier la ligne actuelle avec les *x* lignes suivantes** |
| <kbd>y</kbd> + x + <kbd>w</kbd> | **Copier *x* mots depuis la position du curseur** |
| <kbd>p</kbd> | **Coller** |

##### Étendre la copie

- *Append* : <kbd>v</kbd> puis après avoir sélectionné son bloc, <kbd>y</kbd> pour copier et, coller avec <kbd>p</kbd>. Le contenu sera collé **à la suite de la ligne où l'on se trouve**.

- *Append line* : <kbd>CTRL</kbd> + <kbd>R</kbd> + <kbd>v</kbd> puis après avoir sélectionné son bloc, <kbd>y</kbd> pour copier et, coller avec <kbd>p</kbd>. Le contenu sera collé **sur une nouvelle ligne**.

#### Supprimer du contenu

| Combinaison  | Signification |
| ------------- | ------------- |
| <kbd>d</kbd> + <kbd>d</kbd> | Suppression de la ligne actuelle |
| <kbd>d</kbd> + x + <kbd>j</kbd> | Suppression de la ligne actuelle, avec **les x lignes suivantes** |
| <kbd>d</kbd> + <kbd>w</kbd> | Suppression **d'un mot** |
| <kbd>d</kbd> + x + <kbd>w</kbd> | Suppression **de *x* mots** |

#### Annuler / Revenir

| Combinaison  | Signification |
| ------------- | ------------- |
| <kbd>u</kbd> | *Undo* : revenir à l'action précédente |
| <kbd>CTRL</kbd> + <kbd>R</kbd> | *Redo* : revenir à l'action suivante |






