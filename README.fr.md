# TW-PKM

[English](README.md) · **Français**

![Status](https://img.shields.io/badge/status-experimental-orange)

> [!WARNING]
> **Expérimental — pas encore prêt à l'emploi.** PKM est encore en conception : ses champs, leurs valeurs et les titres de ses tiddlers peuvent changer d'une version à l'autre, sans migration automatique. Ne l'utilisez pas encore dans un wiki auquel vous tenez : essayez-le dans la [démo en ligne](https://nikorion.github.io/TW-PKM/) ou dans un wiki jetable.

Sources du plugin [TiddlyWiki](https://tiddlywiki.com) `$:/plugins/nikorion/pkm`, pour un wiki de gestion des connaissances personnelles (PKM, *personal knowledge management*) : les champs que peut porter un tiddler, leurs vocabulaires contrôlés, icônes, libellés et traductions, une API de lecture, et les contrôles qui éditent ces champs dans l'éditeur de tiddler et dans les colonnes de [TW-Dynamic-Table](https://github.com/nikorion/TW-Dynamic-Table). Du wikitext et du CSS purs, sans JavaScript, sans aucun tiddler du core surchargé. Le dépôt contient aussi le wiki d'intégration, qui charge le plugin avec ses plugins compagnons sur quelques tiddlers de démonstration.

Ce README s'adresse à qui veut modifier le plugin. Ce que signifient les champs pour un utilisateur du wiki, et comment s'en servir en wikitext, relève du readme du plugin lui-même (`src/pkm/language/<lang>/readme.tid`). La [démo en ligne](https://nikorion.github.io/TW-PKM/) est le wiki d'intégration, avec une page Demo.

## Prise en main

Cloner [tw-dev](https://github.com/nikorion/tw-dev) à côté de ce dépôt : `pnpm dev` l'exécute, et il relie lui-même les plugins nikorion que charge le wiki — depuis les clones placés à côté de celui-ci (`../TW-Dynamic-Table`, `../TW-Math`…), pour que vos modifications y soient prises en direct, sinon depuis une copie en lecture seule qu'il récupère sur GitHub. Ni lien symbolique, ni `TIDDLYWIKI_PLUGIN_PATH`, ni droits administrateur. Seul `pnpm build` a encore besoin de `TIDDLYWIKI_PLUGIN_PATH` : le faire pointer sur `../tw-dev/.state/TW-PKM/plugins`, créé par `pnpm dev`.

```sh
pnpm install
pnpm dev     # wiki d'intégration (wiki/) + rechargement à chaud ; l'URL (port libre aléatoire) s'affiche au démarrage
pnpm build   # dist/TW-PKM-Plugin.json + docs/ (wiki de démo, publié par la CI)
```

Le wiki de dev prend le thème Folio dans les sources locales de [TW-Themes](https://github.com/nikorion/TW-Themes). La démo ne contient ni ce thème ni nikorion Layout : elle charge leur version publiée à son ouverture (`demo/online-theme.tid`), et s'ouvre avec Vanilla si elle n'y parvient pas.

`pnpm dev` surveille les sources de tous les plugins que charge le wiki, PKM et ses compagnons, ainsi que `wiki/tiddlers` : une modification de l'un d'eux est poussée directement dans l'onglet de navigateur déjà ouvert, et une modification de `plugin.info` ou d'un module JavaScript redémarre le serveur. **Ne pas recharger l'onglet pour voir une modification** : la page reviendrait telle que le serveur l'a chargée au démarrage, en perdant ce qui a été poussé depuis. Arrêter avec deux Ctrl+C.

Pour charger le plugin dans un autre wiki Node.js, créer un lien symbolique de `src/pkm` en `$TIDDLYWIKI_PLUGIN_PATH/nikorion/pkm` et ajouter `"nikorion/pkm"` au `tiddlywiki.info` de ce wiki. Nécessite TiddlyWiki ≥ 5.3.0.

## Organisation des sources

Le plugin a deux parties, chacune dans son dossier sous `src/pkm/`. `schema/` définit les champs et les expose par l'API de lecture ; `fields/` les dessine et les édite, dans l'éditeur de tiddler et dans les cellules de tableau. La dépendance ne va que dans un sens : `fields/` appelle l'API, jamais les définitions, et `schema/` ignore tout de `fields/`.

**Le schéma (`schema/`)**

| Chemin (sous `src/pkm/schema/`) | Rôle |
|---|---|
| `fields/<field>.tid` | une définition par champ, taguée `$:/tags/nikorion/pkm/Field` : `kind`, et pour un vocabulaire `list`, `groups`/`group-<slug>`, `blank-value`, `tone-<tone>` ; `applies-filter` quand le champ ne s'applique pas à tous les tiddlers ; `deadline: yes` pour une date à tenir |
| `tags/Field.tid` | le tag, dont la `list` donne l'ordre canonique des champs |
| `icons.multids` | un emoji par `<champ>/<valeur>` |
| `colours/<field>.tid` | couleur de repli des pastilles d'un champ `list` (`$:/config/nikorion/pkm/<field>/Colour` ; texte : palette claire, champ `dark` : palette sombre) |
| `api.tid` | l'API de lecture : fonctions `pkm-all-fields`, `pkm-field-*`, `pkm-applies-to`, `pkm-is-stale`, `pkm-actual-value`, `pkm-vocab-*` (`pkm-vocab-tooltip` comprise), `pkm-tones`, procédures `pkm-vocab-item` et `pkm-pill` |

**L'éditeur et les tableaux (`fields/`)**

Cette partie est en trois couches. `controls/` dessine et écrit la valeur d'un champ ; `editor/` et `dyntable/` placent ces contrôles, chacun dans son propre habillage. `editor/` et `dyntable/` appellent `controls/`, jamais l'un l'autre, et `controls/` n'appelle ni l'un ni l'autre — seulement l'API du schéma.

| Chemin (sous `src/pkm/fields/`) | Rôle |
|---|---|
| `controls/<kind>.tid` | un contrôle nu par kind — `nk-vocab-select` / `nk-vocab-radios` (`vocab`), `nk-vocab-checkboxes` (`vocab-list`), `nk-value-input` (`value`), `nk-list-input` (`list`), `nk-date-input` (`date`) — qui écrit le champ de `currentTiddler` ; sans libellé ni bouton de suppression |
| `controls/common.tid` | ce que partagent les contrôles : les chaînes du plugin (`nk-field-text`, `nk-placeholder`), les actions lancées quand un champ change (vider une valeur vide, `icon` qui suit le rôle), la raison pour laquelle un champ est signalé (`nk-stale-hint`) |
| `controls/search-filters.tid` | filtres de complétion des champs libres (`value-search-filter`, `list-search-filter`) |
| `controls/styles.tid` | les styles propres aux contrôles |
| `editor/fields.tid` | `nk-field` : place le contrôle d'un champ dans l'éditeur selon son `kind`, avec un libellé, un bouton de suppression et un cadre rouge ; contenu des lignes (`nk-row-fields`) |
| `editor/EditTemplate/discipline-fields.tid` | ligne au-dessus des tags (`list-before` les tags du core) |
| `editor/EditTemplate/extra-fields.tid` | ligne sous les tags (`list-after` les tags du core), puis les champs libres qu'aucune ligne ne nomme |
| `editor/EditTemplate/vocab-fields.tid` | ligne sous le type, puis les champs à vocabulaire qu'aucune ligne ne nomme |
| `editor/styles.tid` | disposition à l'intérieur de chaque ligne |
| `rows.multids` | les champs que montre chaque ligne, dans l'ordre (`$:/config/nikorion/pkm/row/<row>`) |
| `controls.multids` | champs à vocabulaire dessinés en boutons radio plutôt qu'en liste déroulante dans l'éditeur (`…/control/<field>: radio`) |
| `dyntable/body/<kind>.tid` | modèles de cellule de Dynamic Table, un par kind (`vocab`, `vocab-list`, `value`, `list`, `date`), choisis par leur `nk-dyntable-column-filter` |
| `dyntable/procedures.tid` | ce qu'appellent ces modèles (`nk-pkm-*` : la valeur en lecture, le contrôle nu en édition), importé dans chaque tableau (`$:/tags/nk-dyntable/Procedure`) |
| `dyntable/column-label.tid`, `dyntable/row-tones.tid` | le libellé d'un champ en en-tête de colonne ; les tons d'un enregistrement (`pkm-tones`) en classes de ligne `nk-dyntable-row-<tone>` |
| `dyntable/styles.tid` | les styles propres aux cellules de tableau |

**Les fichiers communs (racine de `src/pkm/`)**

| Chemin (sous `src/pkm/`) | Rôle |
|---|---|
| `plugin.info` | l'identité du plugin ; `dependents` cite Dynamic Table, pour qu'une bibliothèque de plugins l'installe avec PKM |
| `readme.tid`, `history.tid`, `licence.tid` | sélecteurs de langue, le texte étant dans `language/<lang>/` |
| `reference.tid`, `reference/*.tid` | l'onglet *Champs*, généré à partir des définitions (le tableau des champs est aussi transclus par le readme) |
| `readme/controls.tid` | le tableau des contrôles du readme, généré |
| `settings.tid` | l'onglet de réglages (rien à régler pour l'instant) |
| `default-config.multids` | masque les champs de la liste des champs du core |
| `language/lingo.tid` | `pkm-lingo` (rend du wikitext) et `pkm-lingo-text` (chaîne brute, pour les attributs) : les chaînes du plugin dans la langue du wiki, avec repli sur en-GB |
| `language/<lang>/fields.multids` | `Field/<field>/Label`, `…/Description`, `…/Applies` facultatif |
| `language/<lang>/vocab.multids` | libellés `Vocab/<field>/<value>`, `…/Hint` facultatif, `…/Plural` des rôles, noms de groupe `Vocab/<field>/Group/<slug>` (+ `…/Hint`) |
| `language/<lang>/editor.multids` | les chaînes de l'éditeur : génériques (`Fields/<key>`) et propres à un champ quand la formulation l'exige (`Fields/<field>/<key>`) |
| `language/<lang>/reference.multids`, `readme.multids`, `settings.multids` | les chaînes de l'onglet *Champs*, des tableaux du readme et de l'onglet de réglages |

## Fonctionnement

**Le schéma**

- **Les définitions sont des données, l'API est le contrat.** L'éditeur, les tableaux et tout wikitext ne lisent jamais `schema/fields/*` ni les chaînes de langue directement ; ils appellent les fonctions `pkm-*` (via l'opérateur `function`, qui lie les paramètres : une fonction personnalisée appelée comme opérateur direct ne le fait pas, TW 5.4). Renommer un champ de définition ou une clé de langue est une affaire interne ; renommer ou modifier une fonction de l'API casse tous ses appelants.
- **Seul le slug est stocké.** Icônes et libellés sont résolus au rendu, dans la langue du wiki, avec repli sur en-GB, puis sur le slug lui-même.
- **Valeur vide.** Le `blank-value` d'un vocabulaire représente le champ vide et n'est jamais stocké ; les contrôles l'affichent tant que le champ est vide et vident le champ quand on le choisit.
- **Applicabilité.** `applies-filter` (évalué avec `currentTiddler`) dit où un champ a un sens. L'éditeur masque le champ ailleurs — sauf s'il porte une valeur, qu'il continue d'afficher, encadrée de rouge.
- **Échéances.** Un champ `date` est une simple date, sauf si sa définition dit `deadline: yes` : les tableaux la grisent alors une fois passée. `due` est une échéance, `reviewed` non.
- **Tons.** Une valeur de vocabulaire peut porter un ton (`tone-success: done` liste les valeurs au ton `success`). Il dit comment se lit un tiddler qui la porte — fait, écarté —, jamais comment le dessiner ; `pkm-tones` donne les tons d'un tiddler, à partir des seuls champs à vocabulaire qui s'appliquent à lui. Les tableaux traduisent un ton en classe de ligne `nk-dyntable-row-<tone>`. Tons utilisés : `success`, `danger`.
- **Les fonctions non résolues échouent en silence.** Le code qui appelle l'API doit vérifier que le schéma définit un champ (`[[$:/plugins/nikorion/pkm/schema/fields/<field>]get[kind]]`) avant d'appeler une fonction `pkm-*` dessus : une fonction indéfinie appelée via `function` renvoie tous les tiddlers du wiki.

**L'éditeur et les tableaux**

- **Le schéma décide, l'éditeur dessine.** Rien dans `fields/` ne connaît un champ par son nom : `nk-field` lit le `kind` du champ (`vocab`, `vocab-list`, `value`, `list`, `date`), son libellé, sa description, son vocabulaire et son `applies-filter` par l'API, et dessine le contrôle correspondant. Un champ ajouté au schéma reçoit un contrôle sans rien changer dans `fields/`.
- **Aucune surcharge du core.** Chaque ligne est une section taguée `$:/tags/EditTemplate`, placée seulement par son `list-before`/`list-after`. La feuille de style dispose ce qu'il y a dans une ligne, sans jamais apparier les lignes à celles du core : elles restent indépendantes, si bien qu'un encadré des tags qui grandit pousse la ligne suivante vers le bas sans rien décaler sur le côté. Un tiddler du core copié figerait son ancienne version lors d'une mise à jour de TiddlyWiki et entrerait en conflit avec tout autre plugin touchant la même ligne.
- **Le thème dessine les contrôles.** Ils portent les classes de l'éditeur du core (`tc-type-selector`, `tc-edit-add-tag-ui`, `tc-edit-texteditor`…) : un thème qui habille cet éditeur les habille aussi, et sinon Vanilla s'en charge. Les feuilles de style d'ici ne règlent que la disposition, jamais la bordure, la marge intérieure ou l'arrondi d'une saisie. Une couleur est une clé de la palette ; celle qui vise les palettes nikorion se replie sur une clé standard (`var(--tpc-nk-danger-line, <<colour alert-highlight>>)`).
- **Pas de `tag-picker`.** Les champs libres pilotent directement la macro du core `keyboard-driven-input` : `tag-picker` fige le texte indicatif des tags et partage le champ de saisie de tag unique du formulaire, si bien que le raccourci d'enregistrement ajouterait une valeur à moitié tapée comme *tag*.
- **Les tableaux par les points d'extension de Dynamic Table.** Dynamic Table ignore tout du schéma : les tiddlers de `dyntable/` s'y branchent par ses tags (modèles de cellule, libellés de colonne, classes de ligne, procédures), si bien qu'ils restent inertes en son absence, et qu'il reste utilisable sans PKM. Ils s'appuient sur les noms qu'il transmet à un modèle — son README, § Extending from another plugin, est ce contrat.

## Extension

- **Une valeur de vocabulaire** : son slug dans la `list` de `schema/fields/<field>.tid` (pour `role`, aussi dans un `group-<slug>`, sinon elle est proposée avant le premier groupe), son icône dans `schema/icons.multids`, son libellé (et son aide facultative) dans chaque `language/<lang>/vocab.multids`. Un nouveau rôle a aussi besoin de son `…/Plural` dans chaque langue. Sans libellé, une valeur affiche son slug ; sans icône, aucune icône.
- **Un champ** : une définition `schema/fields/<field>.tid` (taguée, avec son `kind`), sa place dans la `list` de `schema/tags/Field.tid`, son libellé et sa description dans chaque `language/<lang>/fields.multids` (et `…/Applies` s'il a un `applies-filter`), ses valeurs comme ci-dessus pour un vocabulaire, un `schema/colours/<field>.tid` pour une liste. L'éditeur et les tableaux le prennent en compte sans rien changer : il arrive en fin de ligne du type (vocabulaire) ou de la ligne sous les tags (libre) tant que `fields/rows.multids` ne le place pas. Lui donner une ligne dans `default-config.multids` pour que la liste des champs du core ne l'affiche pas en double et, si les chaînes génériques de l'éditeur sonnent mal pour lui, ses propres chaînes `Fields/<field>/…`.
- **Un ton** : lister ses valeurs dans un champ `tone-<tone>` de la définition. Il arrive sur une ligne de tableau en `nk-dyntable-row-<tone>` ; styler cette classe si Dynamic Table ne le fait pas (il style `success` et `danger`).
- **Un nouveau `kind`** change le contrat : il demande un contrôle dans `fields/controls/<kind>.tid`, une branche qui le place dans `nk-field-control` (`fields/editor/fields.tid`), sa ligne dans `language/<lang>/readme.multids` (`Readme/Control/<kind>`), et un modèle de cellule `fields/dyntable/body/<kind>.tid` (d'ici là, Dynamic Table affiche la valeur brute).

## Le wiki d'intégration

`wiki/` charge PKM avec tous les plugins compagnons — des plugins autonomes destinés au même digital garden, dont PKM n'a pas besoin : [TW-Dynamic-Table](https://github.com/nikorion/TW-Dynamic-Table) (des tableaux éditables qui ignorent tout du schéma, que PKM leur fait connaître par les points d'extension du tableau), TW-Components, TW-Math, TW-Chart, TW-Hover-Tilt et nikorion Layout. nikorion Layout vient de [TW-Themes](https://github.com/nikorion/TW-Themes), comme le thème Folio du wiki, ses palettes et ses polices. [Detect Language](https://github.com/nikorion/tw-dev/tree/main/src/detect-language) l'ouvre dans la langue du navigateur (en-GB, fr-FR) ; le plugin Dev Lingo de [tw-dev](https://github.com/nikorion/tw-dev) traduit le contenu propre du wiki.

| Chemin | Rôle |
|---|---|
| `wiki/tiddlywiki.info` | les plugins, les langues, les builds `plugin-json` et `demo` |
| `wiki/tiddlers/About.tid` | ouvert en premier : ce qu'est ce wiki (un digital garden issu d'une pratique de PKM) |
| `wiki/tiddlers/Demo.tid` | la page d'entrée : les tiddlers de démo dans un tableau, et ce qu'on peut essayer |
| `wiki/tiddlers/demo/` | tiddlers de démo (tag `PKM Demo`), un par type de rôle |
| `wiki/tiddlers/language/<lang>/*.multids` | les chaînes d'About et de Demo, un fichier chacun, via `dev-lingo` (plugin Dev Lingo, dans tw-dev) |
| `wiki/tiddlers/system/` | config de dev : `$:/config/SyncFilter` (empêche les tiddlers de plugin poussés d'être écrits sur le disque), chemins de fichiers, thème et réglages de dyntable (le client HMR est chargé par `tw-dev` pour la session, jamais stocké ici) |
| `demo/online-theme.tid` | ajouté au seul build de la démo : charge le thème publié par TW-Themes |

Pour ajouter un plugin compagnon, ajouter son `"nikorion/<name>"` à `wiki/tiddlywiki.info`. Rien d'autre : le serveur de dev surveille les sources de chaque plugin qui y est listé, et `$:/config/SyncFilter` exclut déjà tout tiddler `$:/plugins/nikorion/`.

## Lors d'une mise à jour de TiddlyWiki

`pkm-pill` recopie le `tag-body-inner` du core (cascades de couleur et d'icône, `contrastcolour`), une procédure locale à `$:/core/ui/EditTemplate/tags` et donc inaccessible de l'extérieur : la comparer avec le nouveau core et la resynchroniser.

## Installation

**Démo en ligne** : [le wiki de démo de TW-PKM](https://nikorion.github.io/TW-PKM/) — essayez le plugin avant de l'installer.

**Depuis la bibliothèque de plugins nikorion** (TiddlyWiki propose alors chaque nouvelle version en mise à jour, et installe Dynamic Table avec PKM) :

1. Sur [nikorion.github.io/TW-Plugin-Library](https://nikorion.github.io/TW-Plugin-Library/), glissez le bouton **nikorion plugin library** sur votre wiki (une fois par wiki).
2. Ouvrez *Panneau de contrôle → Plugins → Obtenir d'autres plugins → Ouvrir la bibliothèque de plugins*, choisissez l'onglet nikorion et installez **PKM**.

**À la main** : téléchargez [`TW-PKM-Plugin.json`](https://nikorion.github.io/TW-PKM/TW-PKM-Plugin.json) et glissez-le sur votre wiki ; ajoutez [Dynamic Table](https://github.com/nikorion/TW-Dynamic-Table) de la même façon pour les colonnes de tableau.

**Depuis PKM Schema et PKM Fields** (avant la 0.7.0) : désinstallez les deux, installez PKM, puis renommez les tiddlers de réglage que vous aviez créés (`$:/config/nikorion/pkm-schema/…` et `$:/config/nikorion/pkm-fields/…` deviennent `$:/config/nikorion/pkm/…`) et faites pointer tout champ `icon` réglé sur `$:/plugins/nikorion/pkm-schema/icons/…` vers `$:/plugins/nikorion/pkm/schema/icons/…`.

Nécessite TiddlyWiki ≥ 5.3.0.

## Licence

MIT — voir `LICENSE`.
