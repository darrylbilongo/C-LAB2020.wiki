# Explications
Nous avons séparé le projet en deux grands dossiers "Backend" et "Front-end" qui correspondent à leur éponyme.

![image](https://user-images.githubusercontent.com/45404921/83065416-bf4e2f00-a063-11ea-90a6-c64400686282.png)

## Backend

Pour la partie Backend, nous avons décidé de partir sur un schéma type MVC avec le model route et controller en y ajoutant un dossier node_modules et un dossier public.
* controllers: Contient les fichiers permettant de manipuler les données en base de données
* models: Contient les fichiers permettant la structure des données dans la BDD
* node_modules: Contient les différent modules utiles pour la réalisation et le fonctionnement du site
* public: Contient les sons uploadée par les utilisateurs
* routes: Contient les fichiers répertoriant les routes nous permettant les get, post, put, delete

Nous retrouvons également le package.json et package-lock.json qui contient les différents modules et versions de ceux qui sont installé et qu'on utilise  

![image](https://user-images.githubusercontent.com/45404921/83066110-d6d9e780-a064-11ea-9c3e-26e0576fcecb.png)

## Front-End

Dans le front-end nous retrouvons tout les fichiers permettant l'affichage du site.
* node_modules: Comme pour le backend, ceci contient les différent modules utiles pour la réalisation et le fonctionnement du site
* public: ce dossier contient les fichiers de bases du sites (index.html et les images lié à l'index)
* src

![image](https://user-images.githubusercontent.com/45404921/83066543-7eefb080-a065-11ea-96d9-03286120052a.png)

La partie src comprends plusieurs parties également:
* __test__:Contient les différents tests
* component: contient les différents Components
* images: Contient les images utilisées dans les différents components
* service: contient le socket
* App.css: Permet le style et la mise en page du site
* App.js: Permet la navigation dans le site

![image](https://user-images.githubusercontent.com/45404921/83067012-38e71c80-a066-11ea-87fe-31bc88f0f0f6.png)

Comme pour le backend, il y a également les fichiers package.json et package-lock.json.