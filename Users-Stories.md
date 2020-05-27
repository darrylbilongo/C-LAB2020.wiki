**1) En tant qu’utilisateur, j’aimerais m’inscrire afin de pouvoir posséder un compte utilisateur afin de pouvoir être visible sur le long terme.**
> **Description :** En tant qu'utilisateur, il faut pouvoir s'inscrire afin d'apparaître dans le catalogue et de pouvoir le feuilleter. Lors de l'inscription, il faudra indiquer le nom, le prénom, le rôle dans la musique, l'adresse mail, le mot de passe.  
De plus, à l'inscription, une note par défaut sera attribuée à l'utilisateur ( la même pour tout le monde au début ).
Lorsque l'inscription est finie, l'utilisateur doit-être redirigé vers la page de login.

> **Critères de réussite :**
>* Accéder au fonctionnalité du site
>* Pouvoir définir son Mot de Passe 
  
![image](https://user-images.githubusercontent.com/45404921/83074513-94b7a280-a072-11ea-87ba-38c3d0778052.png) 

**2) En tant qu’utilisateur, je veux pouvoir rechercher facilement des créateurs suivant leur rôle.**
> **Description :** Lorsqu'on clique sur le lien de catalogue une liste des utilisateurs doivent être fournies au client.
> Utilisation d'un catalogue dans lequel l'utilisateur peut voir les différentes personnes avec qui il peut collaborer ( Les autres utilisateurs ).  
Il faudra ajouter un sélecteur contenant les différents rôles et un bouton pour valider la recherche (Voir frame). La recherche sera donc associé à une fonction de tri sur base des rôles.  
Les données de l'utilisateur affichées dans le catalogue seront le nom, prénom, rôle et le nombre de collaborations.  
> On peut recupérer les données d'un utilisateur sur le endpoint : /users/:id ( GET )  
>cette requêtes renvoie toutes les données de l'utilisateur :  
> {  
>     id   
>     first_name,  
>     last_name,  
>     email,  
>     password,  
>     role:,  
>     description  
> }

> **Critères de réussite :**
>* Présence du sélecteur et du bouton 
>* Afficher catalogue
>* Fonction Tri

![image](https://user-images.githubusercontent.com/45404921/83074616-bfa1f680-a072-11ea-96ef-916a775a6b33.png)

**3) En tant qu'utilisateur, je souhaite pouvoir accéder au profil de la personne qui m’intéresse lorsque je parcours le catalogue.**
> **Description :** 
Ajouter bouton "Voir profil" dans le "Catalogue"(Voir user story #1) sur chaque personne figurant dans celui-ci. 
Ce bouton doit se situer dans la même ligne que les informations "vitrines" des utilisateurs. Le bouton doit rediriger vers le profil de la personne décrite par les informations de la même ligne que le bouton.
Il faudra utiliser l'id de l'utilisateur comme paramètre de la page /profile/:id  
Il faudra ensuite afficher les informations de l'utilisateur après les avoir récupérés via l'API  
Adresse : GET /users/:id  

> **Critères de réussite :**
>* Ajout du bouton sur chaque ligne d'informations d'utilisateur ( dans le catalogue ).
>* Bouton redirigeant vers le profil indiqué.

![image](https://user-images.githubusercontent.com/45404921/83056075-113b8880-a055-11ea-8c91-28895b31c32a.png)

**4) En tant qu’utilisateur, j’aimerais pouvoir émettre un avis sur un autre utilisateur.**
> **Description :** Les utilisateurs doivent pouvoir préciser s'ils ont travaillé avec un autre utilisateur ou non. Lorsqu'il y a eu une collaboration entre deux utilisateur, on ils peuvent laisser un avis sur leur profil. Si l’utilisateur n'a pas collaboré avec l'autre utilisateur, un petit message indiquant le nombre de personnes ayant collaboré avec le profil visité s'affiche.

> **Critères de réussite :**
>* Pouvoir choisir entre collaboration ou non
>* Envoyer l'avis en backend
>* Pouvoir laisser un avis
>* Afficher le nombre de collaborateur avec un message d'alerte
>* Ajouter en backend s'il y a eu collaboration

![image](https://user-images.githubusercontent.com/45404921/83074825-1c051600-a073-11ea-99a7-4742d75d3b75.png)![image](https://user-images.githubusercontent.com/45404921/83074747-fd068400-a072-11ea-87c9-56cffe58d710.png)

**5) En tant qu'utilisateur j'aimerai pouvoir démarrer un chat avec un utilisateur avec lequel je souhaite collaborer afin de pouvoir rentrer en contact avec celui-ci.**  
> **Description :** L'utilisateur devra pouvoir envoyer des messages à un autre utilisateur dans le but de le contacter pour avoir plus d'informations sur l'utilisateur.  
Il faudra implémenter un  chat ( ou messagerie ) avec un système de sockets ( Socket.io par exemple ) entre back-end en Node js et le front-end en React  
Pour pouvoir garder un historique des conversations, chaque message devra être conservé en base de données dans une table "messages" faisant correspondre les differents messages aux ids des envoyeurs et des destinataires.   
Lien api : /messages/  
Documentation de l'api : /api-docs/

> **Critères de réussite :**
>* Bouton de lien vers le chat sur le profil
>* Garder les méssages des précedentes conversations en DB
>* Méssagerie instantanée grace à Socket.io  

**6) En tant qu'utilisateur, je souhaite avoir accès à mon profil, afin de voir mes informations.**
> **Description :** Chaque utilisateur doit avoir sa page de profil et y voir ses informations. Tels que son nom, prénom, rôle, email et sa description. Le profil doit être accessible grâce à la barre de navigation.  
Le page de profil doit afficher les informations de l'user grâce à l'id rentré en paramètre dans l'url. Donc il faut donc que lorsqu'on clique sur Profil dans navigation, l'id entré en paramètre soit celui de la personne connecté.  
Grâce à cela on pourra utiliser le component profil pour la user stories du catalogue.

> **Critères de réussite :**
>* Page de profil créer avec les informations de l'utilisateur 
>* Profil accessible par la barre de navigation
>* Information lié à l'id en paramètre url


**7) En tant qu'utilisateur je voudrais pouvoir laisser un lien vers mes réseaux afin de montrer mon travail.** 
> **Description :** L'utilisateur doit pouvoir mettre en avant sur son profil, les liens vers ses réseaux tels qu'Instagram, Youtube et Twitter.

**8) En tant qu'utilisateur, je veux avoir un site avec un design simple d'utilisation.**
> **Description :** Utilisation de CSS et de Bootstrap afin d’agencer les éléments de telles sortes que le site ait un design épuré mais tout en étant assez coloré. Les pages ne doivent contenir que des composants absolument nécessaires. REACT aide à la mise en place d’un site assez clair et simple d’utilisation grâce à un système basé sur des composants réutilisables. Le design du site doit faire comprendre clairement à l'utilisateur qu'il se trouve sur un site lié à la musique, notamment par l'image de fond, les couleurs utilisées et les options disponibles ( Onglet organisation de sessions, catalogue de musiciens etc...).

> **Critères de réussite :**
>* Fonctionnalités regroupées le plus simplement possible
>* Barre de navigation avec des mots clairs.
>* Image de fond liée à la musique.
>* Utilisation Bootstrap et CSS.

**9) En tant qu’utilisateur, je veux pouvoir organiser une session avec d’autres artistes.**

**10) En tant qu’utilisateur, j’aimerais pouvoir définir un lieu de rencontre.**

**11) En tant qu’utilisateur, j’aimerais pouvoir contacter un service client afin d’aider à améliorer le site web**

**12) En tant qu’utilisateur, j’aimerais pouvoir envoyer un avertissement pour prévenir d’un problème lié à un utilisateur ou un bug de site.** 

**13) En tant qu’utilisateur, j’aimerais pouvoir importer mes démos**

**14) En tant qu’utilisateur j’aimerais pouvoir facilement partager l’appli web à mon réseau.**

**15) En tant qu’utilisateur, j’aimerais pouvoir émettre un avis sur un lieu.**

**16) En tant qu’administrateur, j’aimerais avoir accès aux formulaires d’améliorations et d’avertissements.** 

**17) En tant qu’administrateur, j’aimerais pouvoir bannir un utilisateur pour des non-respects de droits d’auteurs (lois) et les conditions d’utilisations.**

**18) En tant qu’administrateur, j’aimerais pouvoir enregistrer un lieu professionnel**

**19) En tant que propriétaire d’un lieu, j’aimerais pouvoir mettre à disposition mon bien à un tarif avantageux.**  

**20) En tant que propriétaire d’un lieu, j’aimerais émettre mes règles sur ma propriété.**  
