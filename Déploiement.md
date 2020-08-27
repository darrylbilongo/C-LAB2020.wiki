**Le déploiement a été une très grosse partie lors de cette seconde session (1/3 du projet).**

![Cpanel](https://user-images.githubusercontent.com/45404921/91500284-84a69d80-e8c3-11ea-8554-fe97b2ec7781.png)

Nous avons tout d'abord fait des recherches lié au déploiement, trouver des solutions aux problèmes rencontré à la première session et faire les pours et les contres des différentes techniques de déploiement. Dès lors nous sommes partie sur la solution du CPanel de LWS. Il a fallut un petit temps d'adaptation afin de trouver des astuces.

Cpanel nous a permis un large choix de Setup nous laissant libre sur le déploiement.

* Nous avons pu mettre en place l'application nodeJS
* Nous avions accès à une base de données (Voir plus bas les problèmes rencontrées avec celle-ci
* Nous avons pu créer nos certificats SSL et sécuriser le site grâce à Let's Encrypt.

Nous n'avons pas eu de difficultés au départ, jusqu'à l'écriture en base de données.

La base de données nous a posé énormément de problème et ne récupérait pas les données qu'on lui envoyait.

Nous avons donc implémenter la base de donnée sur un vps. Ainsi, nous pouvions récupérer et écrire la majorité des données mise à part le "Chat" et "l'Import de Musique". Nous rencontrions un problèmes avec le socket.io et le CORS (voir ci-dessous un exemple similaire aux erreurs reçues). 
![Erreur CORS](https://user-images.githubusercontent.com/45404921/91500951-d8fe4d00-e8c4-11ea-85a5-f4545791df77.png)

Nous avons donc pris du temps à trouver une solution et avons finalement décidé d'implémenter le site sur le VPS également et finalement avons réussis à déployé le site avec le "CHAT"
![Chat](https://user-images.githubusercontent.com/45404921/91501242-840f0680-e8c5-11ea-932a-9889878f2c0a.png)
