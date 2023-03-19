# Le mapping dans VIM

Un *mapping* (ou "correspondance") est un système de combinaison permettant de créer un "alias" à **une instruction**.
Nous pouvons créer des **raccourcis** pour simplifier l'utilisation de certaines actions.

## Les modes de VIM

- Le mode normal (dès que l'on arrive dans VIM)
- Le mode insertion (lorsqu'on souhaite écrire du texte)
- Le mode visuel (avec <kbd>v</kbd>)
- Le mode sélection (qui est comme le mode visuel, mais plus restreint : il n'est pas grandement utilisé)
- Le mode commande (avec <kbd>:</kbd> puis ensuite on saisit une commande)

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

On préfixe l'action avec `i` pour dire que c'est une action qui va insérer une ligne.
Le groupe de caractère `<CR>` représente un **retour chariot**.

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