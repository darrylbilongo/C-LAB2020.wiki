## Architecture

L'architecture est assez simple et intuitif. En s'inspirant des réseaux sociaux, nous avons tout d'abords décidé d'implémenter une barre de Navigation dans le haut de la page permettant à l'utilisateur, comme son nom l'indique, à naviguer dans les différents onglets du site.

![image](https://user-images.githubusercontent.com/45404921/83056540-e69dff80-a055-11ea-99c7-958644d087fe.png)

La barre de navigation est différente selon si nous sommes visiteurs ou utilisateur du sites.

Chaque onglet permettant sa fonctionnalité:  
**Visiteur:**
* Home: Permettant d'aller à la page d'accueil des visiteurs où l'on retrouve une description du site et deux boutons
* Register: Permet de se créer un compte dans la base de données
* Login: Permet de se connecter à son compte

**Utilisateur**
* Home: Permettant d'aller à la page d'accueil des utilisateurs où nous retrouvons un carrousel des membres du groupe C-LAB
* Catalog: Permet d'aller à l'onglet où est répertorié tout les utilisateurs du réseaux social
* Profile: Permet d'accéder à son profil
* Settings: Permet de modifier son profil et ses infos
* Support: Permet d'accéder à la page de contact des membres du site
* Logout: Permet de se déconnecter de son compte

## Fonctionnement du site

Pour profiter du site à son plein potentiel, il est idéal de se créer un compte. Ceci fait vous pourrez commencer à prendre contact, donnez vos avis et rechercher des artistes. 

![image](https://user-images.githubusercontent.com/45404921/83057796-b0617f80-a057-11ea-958a-2757b4d3ea60.png)

Dès lors où vous êtes enregistré, vous pourrez naviguer sur l'intégralité du site.

## Techniques de déploiement
Pour la mise en ligne, nous avons tout d'abord chercher à utilisé un hébergeur pour la simplicité du déploiement et du fait qu'un membre du groupe possédait déjà un hébergeur chez OVH qu'il n'utilisait pas. Après avoir commencé à implémenter le front-end du site, nous avons découvert qu'OVH ne prends pas en charge node.js.

Nous avons donc voulu changer d'hébergeur. Cependant après plusieurs recherches, nous n'avons trouvé qu'Heroku mais nous perdions la simplicité qu'avait OVH. Heroku était principalement gratuit pour le déploiement et nous retrouvions plusieurs bugs lors du déploiement. Nous en avons conclu qu'il serait plus simple d'implémenter le site sur le vps.