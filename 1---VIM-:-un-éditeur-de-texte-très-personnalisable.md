**VIM** est un éditeur de tente que l'on peut facilement installer sur des systèmes UNIn mais aussi sur Windows.

Sa particularité est qu'il est **très personnalisable**, à tel point que l'on peut **construire un outil de développement (IDE)**.

VIM décline ses fonctionnalités à l'aide de ***combinaisons de touches***. Fonctionnant à l'origine *sans souris*, il est nécessaire à l'utilisateur de connaître une suite de combinaisons pour **naviguer dans son code**.

## Les combinaisons de base

### Pour naviguer (*motion*)

| Combinaison  | Signification |
| ------------- | ------------- |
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
| <kbd>I</kbd> | Mode insertion (*prepend', **en début de ligne**) : démarre le mode d'insertion (pour écrire), l'écriture **commencera au tout début de la ligne**|
| <kbd>A</kbd> | Mode insertion (*append', **en fin de ligne**) : démarre le mode d'insertion (pour écrire), l'écriture **commencera tout à la fin de la ligne**|
| <kbd>o</kbd> | Mode insertion (*new line*) : démarre le mode d'insertion sur **une nouvelle ligne**|
| <kbd>O</kbd> | Mode insertion (*new line*) **au dessus** : démarre le mode d'insertion sur **une nouvelle ligne au dessus**|

#### Sélectionner un ensemble de lignes

| Combinaison  | Signification |
| ------------- | ------------- |
| <kbd>v</kbd>  | Mode visuel : sélectionne plusieurs blocs |
| <kbd>SHIFT</kbd> + <kbd>v</kbd> | Mode visuel avec ligne : sélectionne plusieurs blocs de lignes |

#### Copier/Coller du contenu

| Combinaison  | Signification |
| ------------- | ------------- |
| <kbd>y</kbd> | **Copier** |
| <kbd>p</kbd> | **Coller** |

##### Étendre la copie

- *Append* : <kbd>v</kbd> puis après avoir sélectionné son bloc, <kbd>y</kbd> pour copier et, coller avec <kbd>p</kbd>. Le contenu sera collé **à la suite de la ligne où l'on se trouve**.

- *Append line* : <kbd>CTRL</kbd> + <kbd>R</kbd> + <kbd>v</kbd> puis après avoir sélectionné son bloc, <kbd>y</kbd> pour copier et, coller avec <kbd>p</kbd>. Le contenu sera collé **sur une nouvelle ligne**.

#### Supprimer du contenu

| Combinaison  | Signification |
| ------------- | ------------- |
| <kbd>d</kbd> + <kbd>d</kbd> | Suppression de la ligne actuelle |
| <kbd>d</kbd> + <kbd>w</kbd> | Suppression **d'un mot** |


#### Annuler / Revenir

| Combinaison  | Signification |
| ------------- | ------------- |
| <kbd>u</kbd> | *Undo* : revenir à l'action précédente |
| <kbd>CTRL</kbd> + <kbd>R</kbd> | *Redo* : revenir à l'action suivante |

## La formule pour effectuer des combinaisons

### *Command* + *Count* + *Motion*

- Command : fait référence à une touche pour manipuler une ligne
- Count : fait référence au **nombre d'éléments**
- Motion : fait référence au **mouvement du curseur** (se référer aux touches pour la navigation ci-dessus)

### Exemples (non exhaustifs, il en existe encore d'autres)

#### Pour la commande de *copier/coller*

| Combinaison  | Signification |
| ------------- | ------------- |
| <kbd>y</kbd> + n | **Copier la ligne actuelle avec les *n* lignes suivantes** |
| <kbd>y</kbd> + n + <kbd>w</kbd> | **Copier *n* mots depuis la position du curseur** |

Un autre exemple, si l'on souhaite copier les 3 lignes du dessus **(avec la ligne actuelle = 4 lignes copiées en tout)** : <kbd>y</kbd> + 3 + <kbd>k</kbd>

#### Pour la commande de *suppression* : 

| Combinaison  | Signification |
| ------------- | ------------- |
| <kbd>d</kbd> + n + <kbd>j</kbd> | Suppression de la ligne actuelle, avec **les n lignes suivantes** |
| <kbd>d</kbd> + n + <kbd>w</kbd> | Suppression **de *n* mots** |


