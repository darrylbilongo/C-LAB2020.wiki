# Green IT
## EcoIndex

Nous avons réfléchis à rendre notre site le plus Green possible et avons fait nos tests grâce à Ecoindex.fr pour valider notre site. 
![Green IT](https://user-images.githubusercontent.com/45404921/91499473-c46c8580-e8c1-11ea-9b41-f2be53861ea1.png)

Comme nous le voyons sur l'image ci-dessus, nous obtenons un score de 85,4/100 qui équivaut à un A, cela signifie que nous entrons dans les sites dit vert.

##  Quelles sont les moyens mis en place pour arriver à cette note ?

### Fluidifier le processus

Nous avons appris qu'un des moyens les plus rapides pour rendre le site Green, est de réduire le temps passé par l'utilisateur sur celui-ci. Pour ce faire, nous évitons le surplus de pages et procédons à une navigation rapide. Quand l'utilisateur va sur le site, soit il connait le site et passe très peu de temps, soit il apprend très vite à s'en servir et limite le temps de compréhension. 

De plus, toutes les pages importante se trouvent sur la barre de navigation. L'utilisateur ira directement à son endroit et ne devra pas passer de page en page.

### Limiter le nombre de domaine servant les ressources

Le fait d'utiliser plusieurs domaines amène le navigateur à établir un lien (une connexion HTTP) avec chacun d'eux. Une fois qu'il récupère la page HTML, il parcourt le DOM et appelle les ressources au fur et à mesure obligeant donc à attendre entre chaques domaines.

C'est pour cela que nous utilisons un seul domaine pour le site web.

### Utiliser un serveur asynchrone

Utiliser un serveur applicatif tel que nodeJS, Nginx ou encore Gwan est spécialement concu pour utiliser le minimum de ressources possibles. Il ne serve pas à traiter peu de requêtes par threads, il maximise l'utilisation de ressources d'un thread évitant de gaspiller les ressources d'un serveur.

**Ce sont pour nous les trois tâches les plus importantes pour rendre le site Green, mais il y a également une dernière limitant la Base de donnée**

#### Désactiver les logs binaires de MySQL

Les logs binaires du serveur MySQL peuvent devenir très volumineux et consomment de la GPU et de l'IO dans le disque dur puisque chaque requête de modification/suppression est inscrite dans le fichier. Les désactiver fait également économiser beaucoup de ressources 