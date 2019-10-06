# Audit de performance : todolistme.net vs. todolistapp

Nous allons présenter dans cette partie un comparatif de performance entre l'application [todolistme.net](http://todolistme.net/) et notre application, [todolistapp](http://dev.thomas-claireau.fr/todolistapp/).

Pour plus de fidélité au niveau des tests de performance, nous avons hébergé notre application sur un serveur en ligne (hébergeur o2switch).

## Explication du test de performance

Nous faisons 5 tests de performance identique par site. Sur chaque donnée récoltée, nous ferons ensuite la moyenne des 5 tests afin d'avoir des résultats fiables sur lesquels nous appuyer.

Après chaque test de performance, chaque application est rechargée entièrement, y compris le cache de l'application.

Concernant l'application [todolistme.net](), nous avons aussi réaliser des tests avec et sans bloqueur de publicité. En effet, nous nous sommes rendu compte que les ressources transférées sur le site pour charger la publicité étaient assez important (chargement infini), ce qui impacte tous les facteurs de performances du site.

### Bonus : relevés de performance avec l'outil "Audit" de Google Dev Tools

Pour compléter nos données, nous avons aussi effectué un test sur chaque application (+ un avec bloqueur de pub pour todolistme.net) avec l'outil d'Audits de Chrome dev tools. 

Grâce à ces données, nous allons pouvoir allez plus loin dans notre audit afin d'optimiser notre application.

Cette outil nous permet de réaliser un test encore plus fiable sur chaque application car il simule la même connexion entre les tests.

Paramètres de l'audit google : 

- Throttling : Connexion 4G optimale
- Sur Desktop
- Performance / Best practices

## Résultats des relevés de performance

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

### [todolistapp](http://dev.thomas-claireau.fr/todolistapp/) - Notre application

Par défaut, notre application ne charge pas de publicité.

| todolistapp               | 1     | 2     | 3     | 4     | 5     | Total |
| ------------------------- | ----- | ----- | ----- | ----- | ----- | ----- |
| Nombre de requêtes        | 12    | 12    | 12    | 12    | 12    | 12    |
| Ressources externes (mb)  | 0,018 | 0,018 | 0,018 | 0,018 | 0,018 | 0,02  |
| Poids des ressources (mb) | 0,04  | 0,04  | 0,04  | 0,04  | 0,04  | 0,04  |
| Chargement total (s)      | 0,71  | 0,45  | 0,47  | 0,41  | 0,31  | 0,47  |
| Chargement du DOM (s)     | 0,74  | 0,48  | 0,48  | 0,42  | 0,31  | 0,49  |
| Chargement de la page (s) | 0,75  | 0,48  | 0,49  | 0,43  | 0,32  | 0,49  |

## Relevés de performance avec l'outil "Audit" de Chrome Dev Tools

Pour visualiser les résultats des tests de performance réalisés par Google, vous pouvez suivre les liens suivants :

-> [todolistme.net (avec pub)](http://dev.thomas-claireau.fr/todolistapp/audits/todolistme.net_audit_avec_pub.html)
-> [todolistme.net (sans pub)](http://dev.thomas-claireau.fr/todolistapp/audits/todolistme.net_audit_sans_pub.html)
-> [todolistapp](http://dev.thomas-claireau.fr/todolistapp/audits/todolistapp_audit.html)

## Conclusions

todolistme (avec pub) :

- chargement infini des ressources due au chargement de la pub (le dom se charge mais ce n'est pas optimisé)
- image pas au bon format
- la page d'accueil lente à charger (chargement des pubs, pas de minification js / css)
- pas de système de cache efficace pour les assets (css, img, js)
- le nombre de requete est trop important : trop de requete pour les pubs (préféré l'utilisation d'un outil pour la pub, le plus opti étant google ads)
- utilisé https sur le site : l'application enregistre les todos des utilisateurs dans le local storage, il est donc préférable de charger le site sur un canal sécurisé
- la version de jquery (2.2.4) n'est pas à jour et contient des failles de sécurité

todolistme (sans pub) :

- résultats meilleurs car la pub n'est pas chargée, mais toujours des problèmes concernant les images, l'https, et la version de jquery
- nombre de requete beaucoup moins important car la pub n'est pas chargé

todolistapp :

- performances optimales : le nombre de requete est faible, le poids des ressources à charger aussi.
- A prendre en considération : il n'y a pas de pub
- Axes d'amélioration : 
  - https
  - charger direct le css et les images (pour gagner plusieurs requetes) -> config webpack ?
  - minifier le js et le css

### 
