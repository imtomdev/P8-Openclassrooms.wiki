Relevé de performance sur le site todolistme.net et sur notre application.

Pour plus de fidélité au niveau des tests de performance, nous avons hébergé notre application sur un serveur en ligne (hébergeur o2switch)

Nous faisons 5 tests de performance par site et nous ferons ensuite la moyenne de ces 5 tests afin d'avoir des résultats fiables sur lesquels nous appuyer

Après chaque test de performance, chaque application est rechargée entièrement, y compris le cache de l'application.

Concernant l'application todolistme.net, nous avons aussi voulu réaliser des tests avec et sans bloqueur de publicité. En effet, nous nous sommes rendu compte que les ressources transférés sur le site pour charger la publicité étaient assez importante (plus de 4 mb), ce qui impacte tous les facteurs de performances du site.

Sans bloqueur de publicité, le chargement des ressources (pub) semble être infini.

todolistme.net (sans bloqueur de publicité)

- Nombre de requêtes (après chargement de la page) : 107
- Ressources externes transférés vers le site : 1,5 mb / 1,4 mb / 1,3 mb / 1,4 mb / 1,5 mb / Total : 1,42 mb
- Poids des ressources : 4,5 mb
- Chargement total (inclus le chargement asynchrones des ressources) : infini
- Chargement du DOM : 2s / 2,1s / 1,76s / 1,78s / 1,85s / Total : 1,89 s
- Chargement de la page : 6,45s / 6,35s / 5,97s / 6,01s / 5,98s / Total : 6,15 s


todolistme.net (avec bloqueur de publicité)

- Nombre de requêtes : 64
- Ressources externes transférés vers le site : 784 kb / 827 kb / 826 kb / 826 kb / 826 kb / Total : 817,8 kb
- Poids des ressources : 2,1 mb
- Chargement total (inclus le chargement asynchrones des ressources) : 3,59s / 5,68s / 5,40s / 5,48s / 4,97s / Total : 5.02s
- Chargement du DOM : 1,31s / 1,73s / 1,51s / 1,28s / 1,58s / Total : 1,48s
- Chargement de la page : 3,27s / 3,63s / 3,18s / 3,58s / 3,23s / Total : 3.37s

dev.thomas-claireau.fr/todolistapp

- Nombre de requêtes : 12
- Ressources externes transférés vers le site : 18,2 kb
- Poids des ressources : 44,4 kb
- Chargement total (inclus le chargement asynchrones des ressources) : 715 ms / 456 ms / 467 ms / 407 ms / 302 ms / Total : 469 ms
- Chargement du DOM : 741 ms / 482 ms / 484 ms / 422 ms / 311 ms / Total : 488 ms
- Chargement de la page : 748 ms / 488 ms / 491 ms / 428 ms / 318 ms / Total : 494 ms

Bonus : outil "Audits" de Chrome Dev Tool

Pour compléter nos données, nous avons effectué un test sur chaque application (+ un avec bloqueur de pub pour todolistme.net) avec l'outil d'Audits de Chrome dev tools. Grâce à ces données, nous allons pouvoir allez plus loin dans notre audit afin d'optimiser notre application.

Cette outil nous permet de réaliser un test encore plus fiable sur chaque application car il simule la même connexion entre les tests.

Paramètres de l'audit google : 

- Throttling : Connexion 4G optimale
- Sur Desktop
- Performance / Best practices




Ajax : 

Chargement des images copy et delete en ajax à chaque ajout / suppression d'une todo

Erreur / Avertissement dans la console :

Problème avec