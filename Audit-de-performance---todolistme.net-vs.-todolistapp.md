Nous allons présenter dans cette partie un comparatif de performance entre l'application [todolistme.net](http://todolistme.net/) et notre application, [todolistapp](http://app.thomas-claireau.fr/openclassrooms/todolistapp/).

Pour plus de fidélité au niveau des tests de performance, nous avons hébergé notre application sur un serveur en ligne (hébergeur o2switch).

<h2 id="explications">Explication du test de performance</h2>

Nous faisons 5 tests de performance identiques par site. Sur chaque donnée récoltée, nous ferons ensuite la moyenne des 5 tests afin d'avoir des résultats fiables sur lesquels nous appuyer.

Après chaque test de performance, chaque application est rechargée entièrement, y compris le cache de l'application.

Concernant l'application [todolistme.net](http://todolistme.net), nous avons aussi réalisé des tests avec et sans bloqueur de publicité. En effet, nous nous sommes rendu compte que les ressources transférées sur le site pour charger la publicité étaient assez important (chargement infini), ce qui impacte tous les facteurs de performances du site.

### Bonus : relevés de performance avec l'outil "Audit" de Google Dev Tools

Pour compléter nos données, nous avons aussi effectué un test sur chaque application (+ un avec bloqueur de pub pour todolistme.net) avec l'outil d'Audits de Chrome dev tools.

Grâce à ces données, nous allons pouvoir allez plus loin dans notre audit afin d'optimiser notre application.

Cet outil nous permet de réaliser un test encore plus fiable sur chaque application car il simule la même connexion entre les tests.

Paramètres de l'audit google :

-   Throttling : Connexion 4G optimale
-   Sur Desktop
-   Performance / Best practices

<h2 id="resultats">Résultats des relevés de performance</h2>

### [todolistme.net](http://todolistme.net/)

#### Avec la publicité

| todolistme.net            | 1      | 2      | 3      | 4      | 5      | Total  |
| ------------------------- | ------ | ------ | ------ | ------ | ------ | ------ |
| Nombre de requêtes        | 107    | 107    | 107    | 107    | 107    | 107    |
| Ressources externes (mb)  | 1,5    | 1,4    | 1,3    | 1,4    | 1,5    | 1,42   |
| Poids des ressources (mb) | 4,5    | 4,5    | 4,5    | 4,5    | 4,5    | 4,50   |
| Chargement total (s)      | infini | infini | infini | infini | infini | infini |
| Chargement du DOM (s)     | 2      | 2,1    | 1,76   | 1,78   | 1,85   | 1,90   |
| Chargement de la page (s) | 6,45   | 6,35   | 5,97   | 6,01   | 5,98   | 6,15   |

#### Sans la publicité

| tolistme.net (sans pub)   | 1    | 2    | 3    | 4    | 5    | Total |
| ------------------------- | ---- | ---- | ---- | ---- | ---- | ----- |
| Nombre de requêtes        | 64   | 64   | 64   | 64   | 64   | 64    |
| Ressources externes (mb)  | 0,78 | 0,83 | 0,83 | 0,83 | 0,82 | 0,82  |
| Poids des ressources (mb) | 2,1  | 2,1  | 2,1  | 2,1  | 2,1  | 2,10  |
| Chargement total (s)      | 3,59 | 5,68 | 5,40 | 5,48 | 4,97 | 5,02  |
| Chargement du DOM (s)     | 1,31 | 1,73 | 1,51 | 1,28 | 1,58 | 1,48  |
| Chargement de la page (s) | 3,27 | 3,63 | 3,18 | 3,58 | 3,23 | 3,38  |

### [todolistapp](http://app.thomas-claireau.fr/openclassrooms/todolistapp/) - Notre application

Par défaut, notre application ne charge pas de publicité.

| todolistapp               | 1     | 2     | 3     | 4     | 5     | Total |
| ------------------------- | ----- | ----- | ----- | ----- | ----- | ----- |
| Nombre de requêtes        | 12    | 12    | 12    | 12    | 12    | 12    |
| Ressources externes (mb)  | 0,018 | 0,018 | 0,018 | 0,018 | 0,018 | 0,02  |
| Poids des ressources (mb) | 0,04  | 0,04  | 0,04  | 0,04  | 0,04  | 0,04  |
| Chargement total (s)      | 0,71  | 0,45  | 0,47  | 0,41  | 0,31  | 0,47  |
| Chargement du DOM (s)     | 0,74  | 0,48  | 0,48  | 0,42  | 0,31  | 0,49  |
| Chargement de la page (s) | 0,75  | 0,48  | 0,49  | 0,43  | 0,32  | 0,49  |

## Relevés de performance avec l'outil "Audit" de Chrome Dev Tools <span id="resultats-cdt"></span>

Pour visualiser les résultats des tests de performance réalisés par Google, vous pouvez suivre les liens suivants :

-   [todolistme.net (avec pub)](http://app.thomas-claireau.fr/openclassrooms/todolistapp/audits/todolistme.net_audit_avec_pub.html)
-   [todolistme.net (sans pub)](http://app.thomas-claireau.fr/openclassrooms/todolistapp/audits/todolistme.net_audit_sans_pub.html)
-   [todolistapp](http://app.thomas-claireau.fr/openclassrooms/todolistapp/audits/todolistapp_audit.html)

<h2 id="conclusions">Conclusions</h2>

Nos résultats ainsi que les comptes rendu de l'outil "Audits" de Google nous permettent de montrer que le site todolistme.net est beaucoup moins performant que notre application. Néanmoins, tous les résultats présentés ici sont à nuancer car la pub présente sur le site todolistme.net joue un rôle important sur la performance du site. Pour cela, nous avons réaliser deux tests sur le site todolistme.net : avec et sans pub (à l'aide d'un bloqueur de publicité).

### todolistme.net : pub vs sans pub

Les résultats sont ici logiques : le chargement de la page est beaucoup plus rapide sur le site quand les pubs ne sont pas chargées.

Au niveau de nos résultats, nous avons observé que le chargement total des ressources étaient "infini" quand le site chargeait les pubs. Cela est du au fait que la publicité n'est pas bien optimisée.

Dans le cas d'une application légère comme la todolist, cela n'impacte pas forcément le chargement du DOM et de l'application. Néanmoins, sur une application complexe, cela peut s'avérer contraignant pour exécuter des requêtes en fonction du comportement des utilisateurs.

### todolistme.net (sans pub) vs. todolistapp

Au vu de nos résultats, il était plus logique de comparer nos deux applications en bloquant la publicité sur todolistme.net, afin de se rapprocher au maximum du comportement actuel de notre application.

#### Format des images

Le format des images n'est pas bon sur le site todolistme.net. Il faut faire attention à utiliser les bons formats d'image tel que PNG ou JPEG afin de bénéficier d'une meilleur compression des images, et donc d'optimiser le poids des ressources chargées.

#### Traitements des sources js et css

D'une application à l'autre, les sources js et css pourraient être optimisées. Pour commencer, le javascript et le css ne sont pas minifiés. Lors du passage en production d'une application, il est essentiel de minifier les fichiers javascript et css afin d'optimiser, une nouvelle fois, le poids des ressources chargées.

Concrètement la minification d'un fichier permet de supprimer les espaces et les sauts de ligne entre les lignes de code et réduire la longueur des variables. Le code devient incompréhensible, c'est pour cela qu'il faut seulement le faire lorsqu'une application est entièrement fonctionnelle.

#### https

Un point faible des deux applications est qu'elle ne charge pas dans un canal sécurisé comme le https. Il n'est pas forcément nécessaire de passer toutes les applications et sites en https mais dans le cas où on traite et enregistre des todos qui peuvent comporter des données sensibles (mot de passe, email etc...), il est nécessaire de charger les ressources sur un canal sécurisé.

#### jQuery

Sur l'application todolistme.net, la version de jQuery utilisé est obsolète et contient des failles de sécurité. C'est encore une fois contraignant par rapport à la gestion des données sensibles des utilisateurs.

Cela nous permet d'introduire dans cet audit le concept de gestion des paquets utilisé dans une application. Une fois en production, une application doit toujours être surveillée pour maintenir à jour les versions des librairies js ou css utilisées. C'est déjà le cas sur notre application, qui est construite avec la gestion des dépendances de NodeJS.

#### Webpack, une amélioration ?

Une amélioration possible de notre application serait d'utilisé Webpack, le gestionnaire de module qui nous permettrait de rectifier plusieurs choses sur l'application :

-   Minifier le JS et le CSS
-   Diminuer le nombre de requête dans le fichier index.html
-   Pouvoir utiliser le lazyLoading qui permet de charger seulement le code quand on en a besoin (augmentation des performances)
-   Avoir un système de cache plus efficace
-   Lors du développement : avoir une gestion des erreurs plus efficaces (couplé à nos tests unitaires)
-   Le code de l'application serait plus maintenable

Vous pouvez observer une version de l'[application en Webpack ici](http://app.thomas-claireau.fr/openclassrooms/todolistapp/webpack/) ainsi que [le code optimisé](https://github.com/thomas-claireau/P8-Openclassrooms/tree/webpack)

A titre de comparaison, vous pouvez aussi [observer le résultat](http://app.thomas-claireau.fr/openclassrooms/todolistapp/audits/todolistapp_webpack_audit.html) de l'audit de Chrome Dev Tools
