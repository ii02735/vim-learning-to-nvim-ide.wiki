# Le mapping dans VIM

Un *mapping* (ou "correspondance") est un système de combinaison permettant de créer un "alias" à **une instruction**.
Nous pouvons créer des **raccourcis** pour simplifier l'utilisation de certaines actions.

## Les modes de VIM

- Le mode normal (dès que l'on arrive dans VIM)
- Le mode insertion (lorsqu'on souhaite écrire du texte)
- Le mode visuel (avec <kbd>v</kbd>)
- Le mode sélection (qui est comme le mode visuel, mais plus restreint : il n'est pas grandement utilisé)
- Le mode commande (avec <kbd>:</kbd> puis ensuite on saisit une commande, et on appuie sur **entrée** pour qu'elle soit appliquée)

Pour chacun des modes, on peut appliquer des **mapping**.

C'est à dire que certains mappings, ne pourront fonctionner **que si l'on se trouve bien dans un mode spécifique**.


### Syntaxe

Il existe 2 manières d'appliquer un mapping.

- **Directement depuis VIM** : on rentre dans le **mode commande** avec <kbd>:</kbd> puis on saisit le type de mapping souhaité : 

```vim
:nmap <combinaison souhaitée> <action à réaliser>
```

Voici un exemple où l'on souhaite insérer un shebang pour un fichier de script shell. On décide d'associer cette action à la combinaison <kbd>s</kbd> + <kbd>h</kbd> : 

```vim
:nmap sh i#!/bin/sh <CR>
```

On préfixe l'action avec `i` pour **déclencher le mode insertion**, pour écrire `#!/bin/sh`.
Le groupe de caractère `<CR>` représente un **retour chariot**.

**Attention :** le mapping ne sera actif que pour la **session vim en cours**. Ainsi, à la fermeture de l'éditeur, ce mapping sera perdu.
Pour le rendre persistant, il faut la rédiger dans le fichier de configuration `.vimrc` comme présenté ci-dessous.

- Depuis le **fichier de configuration `.vimrc`** (qui devrait être créé **dans le répertoire personnel**)

Si on reprend notre exemple si dessus, notre mapping se présente de la manière suivante : 

```vim
nmap sh i#/bin/sh <CR>
```
## Le mode récursif et non récursif

Les mapping peuvent être utilisés **récursivement.**
C'est à dire, qu'un mapping peut être réutilisé dans un autre.
À l'inverse, un mapping non récursif, *ne peut être réutilisé*.

## Liste des mappings

| Récursif | Non récursif |  Mode
|----------|--------------|----------
|  `nmap`  |  `nnoremap`  | Normal
|  `imap`  |  `inoremap`  | Insertion
|  `vmap`  |  `vnoremap`  | Visuel
|  `smap`  |  `snoremap`  | Sélection
|  `cmap`  |  `cnoremap`  | Commande (<kbd>:</kbd>)

Il est possible d'avoir la liste des **mappings existants** pour chaque mode, en saisissant le type de mapping en mode commande.

Si on souhaite avoir les mappings qui existent pour le mode normal, nous allons saisir la commande suivante : 

```vim
:nmap
```

### Exemple de récursivité

Nous souhaitons que la touche <kbd>b</kbd> produise l'insertion de 3 caractères `a`.

On peut rédiger ce raccourci en mode normal ou insertion.
**Attention :** si l'on décide d'opter pour le mode insertion, la touche <kbd>b</kbd> n'écrira plus le caractère `b`, mais 3 caractères `a`.

- **En mode normal**

```vim
:nmap b iaaa
``` 

- **En mode insertion** : rappel, il faut d'abord passer en mode insertion (<kbd>i</kbd>) avant de saisir la combinaison, ici <kbd>b</lbd>

```vim
:imap b aaa
```

Maintenant, on décide d'appliquer un nouveau mapping où en appuyant sur la touche <kbd>a</kbd>, on souhaite avoir 3 caractères `c` : 

- **En mode normal**

```vim
:nmap a iccc
``` 

- **En mode insertion**

```vim
:imap a ccc
```

En mode insertion nous allons remarquer qu'en appuyant sur la touche <kbd>b</kbd>, nous allons avoir **9 caractères `c`**.
Car le mapping `imap b aaa` est précisé comme étant récursif, ainsi notre second mapping va **réutiliser notre premier mapping** : 

- `:imap b aaa` : pour b, cela va écrire 3 a
- `:imap a ccc` pour a, va écrire 3 c. Mais comme le premier mapping est **récursif, cela va l'affecter** : pour b, cela va écrire **3 x 3c = 9 c**.

Pour éviter que le second mapping réutilise le premier, il faut que le premier soit précisé comme **non récursif** : 

- `:inoremap b aaa` : pour b, cela va écrire 3 a, et ne peut être réutilisé par les autres mappings.
- `:imap a ccc` pour a, va écrire 3 c.
