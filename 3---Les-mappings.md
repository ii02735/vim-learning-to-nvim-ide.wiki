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

Directement depuis VIM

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