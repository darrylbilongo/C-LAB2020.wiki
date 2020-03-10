**1) En tant qu’utilisateur, je veux pouvoir rechercher facilement des créateurs suivant des caractéristiques définies et entrer en relation avec eux.**
> **Critères de réussite :** Le site doit pouvoir afficher un catalogue complet de tous les utilisateurs de ce site. Il doit aussi pouvoir avoir une fonction de tri permettant de faciliter la recherche. Un moyen de contacter la personne doit être à disposition de l’utilisateur afin que les collaborations se fassent.

> **Description :** Utilisation d’une base de données pour pouvoir stocker tous les utilisateurs différents. Pouvoir afficher seulement certaines tables de la base de données grâce à la fonction de tri. Utilisation de MySql ou de MongoDb. De plus, un système de communication doit être disponible (mail, messagerie, chat, numéro de téléphone pour Whattsapp). Pour les coordonnées telles que mail, numéro de téléphone ou encore messenger, un simple champ de formulaire à l’inscription est suffisant. Dans le cas d’un chat, on passera par l’utilisation de socket.io et node js. 

**2) En tant qu’utilisateur, j’aimerais m’inscrire afin de pouvoir posséder un compte utilisateur afin de pouvoir être visible sur le long terme et faire un système de notes.**

> **Critères de réussite :** Après inscription sur le site, l’utilisateur peut accéder et fonctionnalités réservées aux membres du site et ainsi avoir un mot de passe défini pour les prochaines utilisations et l’historique de son activité sur le site. 

> **Description :** Création d’un compte utilisateur en base de données associé aux informations de base de l’utilisateur (email, nom, prénom, mot de passe etc.…). Mise en place de la base de données MongoDb ou MySQL pour pouvoir manipuler ces données après l’inscription. Création d’une variable “note” qui sera un chiffre décimal de maximum 5 et minimum 1, afin de pouvoir éliminer les ‘mauvais utilisateurs’.
  

**3) En tant qu'utilisateur, je veux avoir un site avec un design simple d'utilisation.**

> **Critères de réussite :** Le site doit pouvoir être compréhensible par une personne qui découvre le site d’une quelconque manière. Il doit posséder toutes les fonctionnalités essentielles mais regrouper le plus simplement possible.  

> **Description :** Utilisation de CSS et de Bootstrap afin d’agencer les éléments de telles sortes que le site ait un design épuré mais tout en étant assez coloré. Les pages ne doivent contenir que des composants absolument nécessaires. REACT aide à la mise en place d’un site assez clair et simple d’utilisation grâce à un système basé sur des composants réutilisables. 
  

**4) En tant qu’utilisateur, je veux pouvoir facilement modifier les informations de mon compte.**

**5) En tant qu’utilisateur, je veux pouvoir organiser une session avec d’autres artistes.** 

**6) En tant qu’utilisateur, j’aimerais pouvoir définir un lieu de rencontre.**

**7) En tant qu’utilisateur, j’aimerais pouvoir contacter un service client afin d’aider à améliorer le site web**

**8) En tant qu’utilisateur, j’aimerais pouvoir envoyer un avertissement pour prévenir d’un problème lié à un utilisateur ou un bug de site.**

**9) En tant qu’utilisateur, j’aimerais pouvoir importer mes démos ou laisser un lien vers mes réseaux afin de montrer mon travail.**

**10) En tant qu’utilisateur j’aimerais pouvoir facilement partager l’appli web à mon réseau.** 

**11) En tant qu’utilisateur, j’aimerais pouvoir émettre un avis sur un autre utilisateur.**

**12) En tant qu’utilisateur, j’aimerais pouvoir émettre un avis sur un lieu.**

**13) En tant qu’administrateur, j’aimerais avoir accès aux formulaires d’améliorations et d’avertissements.**

**14) En tant qu’administrateur, j’aimerais pouvoir bannir un utilisateur pour des non-respects de droits d’auteurs (lois) et les conditions d’utilisations.**

**15) En tant qu’administrateur, j’aimerais pouvoir enregistrer un lieu professionnel** 

**16) En tant que propriétaire d’un lieu, j’aimerais pouvoir mettre à disposition mon bien à un tarif avantageux.**

**17) En tant que propriétaire d’un lieu, j’aimerais émettre mes règles sur ma propriété.**  