# Front-End :
## Angular
Publié en 2010 par Google. C'est un framework javascript basé sur typescript. Il a été publié avant react. Aujourd'hui, il s'appelle Angular, mais avant 2016, il y avait un suffixe «JS». JS a été radié de son nom après la sortie de Angular 2+. Le 11 septembre 2019, sa dernière version, Angular 8.2.6, a été publiée . Google et Wix sont parmi les entreprises les plus populaires utilisant Angular.

## React
Publié en 2013 par Facebook. Il est principalement utilisé dans les sites Web à fort trafic. Il a été développé lorsque les publicités Facebook ont commencé à gagner du trafic et ont rencontré des problèmes de codage et de maintenance, décrivant certains problèmes. Sa dernière version, 16.9.0, est sortie le 8 août 2019. Ils ont été résolus avec la sortie de cette bibliothèque de Javascript. Whatsapp, Instagram, Paypal, Glassdoor, BBC sont quelques-unes des entreprises populaires qui utilisent React. Il est hautement dynamique et offre un excellent support pour la création d’interfaces utilisateur interactives.

## Notre Choix 
Nous avons décidé de nous lancer sur du React pour plusieurs raisons.
1. Certains d’entre nous ont déjà utilisé le framework React Native mais nous ne l’avons pas utilisé à son plein potentiel. Nous avons donc décidé de partir sur du React pour approfondir nos connaissances et pouvoir utiliser les différentes fonctionnalités offertes par celui-ci.
2. Bien que Angular et React soit aussi utilisé l’un que l’autre, nous nous lançons sur du React pour sa flexibilité. En effet Angular offre tout le nécessaire pour se lancer dans une application et donc il n’est nullement besoin d’utiliser d’autres outils. Certains pourront voir cela comme un avantage. Nous ne le percevons pas de cette manière. Certes React, offre moins de fonctionnalités à la base mais grâce à cela, nous pouvons facilement combiner ce framework avec d’autre langage et outils pour avoir une application Web originale, dynamique et étonnante.
3. Le fait que React soit publié par Facebook, nous dirige vers ce Framework. C-Lab étant une application web se rapprochant du réseau social, il nous est plus facile de nous rapprocher d’une entreprise ayant la même optique que nous.
4. React utilise un DOM virtuel contrairement à son opposant qui utilise un réel DOM. Le fait qu'Angular utilise un DOM réel, nous éloigne de ce Framework. Il serait plus complexe à gérer et nous ne possédons pas suffisamment de connaissance que pour régler les bugs qui peuvent survenir. 
***
# Back-End :
## mySQL
Le serveur de base de données MySQL est la base de données Open Source la plus populaire. La partie "SQL" de MySQL signifie "Strutured Query Language", qui est un langage interactif et de programmation standard pour obtenir des informations et mettre à jour une base de données. MySQL est un système de gestion de bases de données relationnelles. Il est distribué sous une double licence GPL et propriétaire.

MySQL n’est pas adapté au systèmes de grandes tailles. Etant donné notre projet, nous n’avons pas besoin de stocker énormément de données. MySQL peut donc nous suffire. De plus, nous avons besoin de masquer les données sensibles (comme le mot de passe de l’utilisateur), MariaDB ne permet pas cela. Pour terminer, certains membres du groupe, ont des facilités avec MySQL, cela nous permet donc de ne pas trop s’attarder sur l’apprentissage de MariaDB et donc, de gagner du temps.

## MongoDB
MongoDB est une base de données open source qui utilise un modèle de données orienté document. MongoDB est l'un des nombreux types de bases de données qui se posent au milieu des années 2000 sous la bannière NoSQL. Au lieu d'utiliser des tables et des lignes comme dans les bases de données relationnelles, MongoDB est construit sur une architecture de collections et de documents. Les documents comprennent des ensembles de paires clé-valeur et sont l'unité de base de données dans MongoDB. Les collections contiennent des ensembles de documents et fonctionnent comme l'équivalent des tables de base de données relationnelles.

## MariaDB
MariaDB possède 12 nouveaux moteurs de stockage que MySQL n’a pas. De plus, MariaDB est plus rapide et plus performant que MySQL. L’INSERT de MariaDB s’effectue 24% plus vite que celui celui de MySQL standart. MariaDB est livré avec de nouvelles fonctionnalités et extension telles que JSON, KILL et WITH. Cependant, MySQL autorise le masquage des données et a des colonnes dynamique contrairement à MariaDB.

## Notre Choix 
Nous avons décidé de nous lancer sur du mySQL :
1. Nos données comporteront des liens logiques, il serait donc plus agréable de partir sur une base de données relationnelle.
2. Nous ne devrons pas faire énormément de requêtes et vu la taille de l’application, partir sur du MongoDB pourrait nous rendre la tâche bien plus compliqué dans le futur.
Nous savons certes que d’autre SGBDR libre existe tel que PostGreSQL qui est plus robuste et performant que mySQL. Cependant, l’application de demande pas énormément de travail et pour le peu qu’elle demande, nous ne nous voyons pas partir sur un SGBDR que nous ne connaissons pas.

Pour tester le backend, nous avons décidé d'utiliser Insomnia. Cet outil, nous a permis de tester les différents route à la base de données.

![image](https://user-images.githubusercontent.com/45404921/83074097-e4e23500-a071-11ea-86bf-3fbb9807d0cc.png)
