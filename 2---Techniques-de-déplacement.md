# Privilégier le clavier à la souris

VIM encore une fois, ne privilégie pas la souris pour naviguer son code.
Tout se fait via des combinaisons de touches.

Voici un ensemble de combinaisons de touches pour justement **accélérer sa navigation**, et se débarrasser la souris derrière.

## Mouvements horizontaux

| Combinaison  | Signification |
| ------------- | ------------- |
| <kbd>_</kbd> | Revenir au **début de la ligne** |
| <kbd>0</kbd> | Revenir au **tout début de la ligne (colonne 1 / "caractère zéro")** | 
| <kbd>$</kbd> | Avancer **jusqu'à la fin de la ligne** |

### Pour bouger à un **caractère spécifique**

| Combinaison  | Signification |
| ------------- | ------------- |
| <kbd>f</kbd> + un caractère | Se positionner **sur** un caractère indiqué |
| <kbd>F</kbd> + un caractère | Idem qu'au dessus, mais regarde **derrière / ce qu'il y a avant le curseur** |
| <kbd>t</kbd> + un caractère | Se positionner **juste avant** un caractère indiqué (exclut le caractère indiqué) |
| <kbd>T</kbd> + un caractère | Idem qu'au dessus, mais regarde **derrière / ce qu'il y a avant le curseur** |

Pour se rendre à **l'occurrence de caractère suivante** : <kbd>;</kbd>

Pour se rendre à **l'occurrence de caractère précédente** : <kbd>,</kbd>

### Appliquer des commandes avec ces moyens de déplacement

Pour rappel, la formule étant ***Command* + *Count* + *Motion***

- **Supprimer ce qu'il y a **AVEC* un caractère indiqué*** : <kbd>d</kbd> + <kbd>f</kbd> + un caractère
- **Supprimer ce qu'il y a *AVANT un caractère indiqué*** : <kbd>d</kbd> + <kbd>T</kbd> + un caractère
- **Supprimer ce qu'il y a *après un caractère indiqué*** : <kbd>d</kbd> + <kbd>t</kbd> + un caractère

Les formules suivantes sont spéciales, car <kbd>_</kbd> et <kbd>$</kbd> indiquent implicitement le nombre de caractères (occurrences). Nous n'avons pas besoin de préciser de comptage ici.

- ***Sélectionner* le reste de la ligne à partir du curseur** : <kbd>v</kbd> + <kbd>$</kbd>
- ***Sélectionner* le reste de la ligne *avant* le curseur** : <kbd>v</kbd> + <kbd>_</kbd>

**Attention :** ces commandes supprimeront tout ce qui se trouve **jusqu'à ce qu'à la fin d'un mot ou à l'apparition d'une nouvelle occurrence !**

