Pour la sécurité, il nous a fallu énuméré les différents endroits où l'on pouvait être attaqué et où une menace pouvait être potentiel.

## Serveur
### Menaces

* **Penétration du système**

* **Capture du Trafic http**

* **Saturation des communications**

### Risques
* crash du système
* intégrité

### Solutions
* Sécuriser le site en https
> L'HyperText Transfer Protocol Secure (HTTPS, littéralement « protocole de transfert hypertextuel sécurisé ») est la combinaison du HTTP avec une couche de chiffrement comme SSL ou TLS.  
>  
>HTTPS permet au visiteur de vérifier l'identité du site web auquel il accède, grâce à un certificat d'authentification émis par une autorité tierce, réputée fiable (et faisant généralement partie de la liste blanche des navigateurs internet). Il garantit théoriquement la confidentialité et l'intégrité des données envoyées par l'utilisateur (notamment des informations entrées dans les formulaires) et reçues du serveur. Il peut permettre de valider l'identité du visiteur, si celui-ci utilise également un certificat d'authentification client.  
>  
>HTTPS est généralement utilisé pour les transactions financières en ligne : commerce électronique, banque en ligne, courtage en ligne, etc. Il est aussi utilisé pour la consultation de données privées, comme les courriers électroniques,   par exemple.   
>_source: [Wikipédia](https://fr.wikipedia.org/wiki/HyperText_Transfer_Protocol_Secure)_

### Mise en place:
Grâce à CPanel, nous avons pu mettre en place la sécurité lié à HTTPS avec Let's Encrypt pour avoir une sécurité SSL.  

La plus grosse difficulté lors de l'implémentation de cette sécurité, était de redirigé la page HTTP vers la page HTTPS. Notre site n'affichait plus les images dans le site en HTTP mais le site HTTPS était totalement fonctionnel.

## Logiciel
### Menaces
* authentification
> Mauvaise gestion des mdps de la sessions et pas de chiffrement
* attaque par injection  

###  Risques  
* Fishing
* Boucle infini
*Action à l'insu de la victime

### Solutions
* authentification
* injection de contenu
* sql injection

### Mise en place
* Le site est continuellement mis à jour (framework, librairies,...)
* Les données sont accessible en backend mais pas en front
* Les mots de passes sont chifrés (voir ci-dessous)

## Base de données  
L'endroit qu'il faut sécuriser au maximum. C'est dans cet endroit que nous récupérons et stockons les infos personnel de nos utilisateurs et qui doivent être protégées.

### Menaces
* Accès non autorisé
* Déni de service

### Risques
* Données inaccessibles
* Données corrompues
* Données volées

### Solutions
* isolation de l'accès à la DB
* authentification forte

## Chiffrement des Mots de Passes
Nous utilisons bcrypt et jwt 
* jwt: Nous permets d'utiliser des tokens qui sont symboliquement des signatures numériques
* bcrypt: Nous permet d'hasher les mots de passes selon un algorithme afin de les chiffrés mais est également une fonction adaptatives qui nous permets d’augmenter le nombre d'itérations pour la rendre plus lente pour mieux résisté. 

## Sécurité à l'inscription
Nous avons décidé de sécuriser tant que possible les données de nos utilisateurs. L'utilisateur est obligé de choisir un mot de passe contenant : 
* Minimum 8 caractères
* Minimum une majuscule
* Minimum un chiffre
Il doit de plus le confirmer afin d'être bien sûr de ne pas s'être trompé lors de l'encodage.
On vérifie bien que l'adresse mail contient un arobase. 
Des messages d'erreurs s'affichent si une (ou plusieurs) des conditions n'est pas respectée.
![Inscription Erreur](https://user-images.githubusercontent.com/56070747/91495706-3ab9b980-e8bb-11ea-934e-5e341b02fb93.png)