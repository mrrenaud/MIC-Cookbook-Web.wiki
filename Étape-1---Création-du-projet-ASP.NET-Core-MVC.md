Dans cette partie, nous allons ajouter un nouveau projet ASP.NET Core MVC à notre solution. 

> Les captures d'écran qui suivent sont générée à partir de Visual Studio 2019 preview - Update 2.0

1. Ouvrez Visual Studio à partir du fichier `Mic.CookBook.Web.sln` qui se trouve dans le dossier. Réalisez un "clic-droit" sur le nom de la solution Mic.CookBook.Web, placez votre curseur sur `Ajouter/Add`, puis cliquez sur `Nouveau projet...`
![Step  1 - 1](https://github.com/aclerbois/MIC-Cookbook-Web/raw/master/resources/images/1-1.jpg)

2. Un assistant apparait et Visual Studio nous invite à selectionner le type de projet que nous souhaitons créer. Selectionnez `Application web ASP.NET Core`:
![Step  1 - 2](https://github.com/aclerbois/MIC-Cookbook-Web/raw/master/resources/images/1-2.jpg)

3. Indiquez le nom du projet que vous souhaitez : `Mic.CookBook.Web`:
![Step  1 - 3](https://github.com/aclerbois/MIC-Cookbook-Web/raw/master/resources/images/1-3.jpg)

4. Un nouvel assistant apparait sur votre écran, celui-ci vous propose de choisir le template de ASP.NET Core application que vous désirez que Visual Studio créé pour vous. 
> Sachez qu'il est tout à fait possible de démarrer un projet vide et d'ajouter toutes les fonctionnalités que vous le souhaitez manuellement. Mais pour notre Workshop, nous allons prendre `Application Web (Model-View-Controller`:
![Step  1 - 4](https://github.com/aclerbois/MIC-Cookbook-Web/raw/master/resources/images/1-4.jpg)

5. Visual Studio va créer le strict minimum que vous devez avoir pour pouvoir obtenir une application ASP.NET Core avec le design pattern MVC (Model View Controller).
![Step  1 - 5](https://github.com/aclerbois/MIC-Cookbook-Web/raw/master/resources/images/1-5.jpg)

6. Nous pouvons maintenant compiler notre projet pour la première fois. Rendez-vous dans la barre de menu, ouvrez le menu `Build` et cliquez sur `Générer la solution`.
> Notez qu'il y a, à la droite du menu `Générer la solution`, une combinaison de touche pour vous permettre de générer la solution sans devoir prendre la souris. Vous pourrez donc également presser simulatanément les touches `CTRL`+ `MAJ` + `B` afin de générer votre solution. 
![Step  1 - 6](https://github.com/aclerbois/MIC-Cookbook-Web/raw/master/resources/images/1-6.jpg)
7. Nous allons démarrer notre application pour la première fois, cliquez sur `Debug` > `Démarrer le deboggage` (ou la touche de raccourci `F5`. Au premier lancement de votre application, Visual Studio va vous inviter à activer la certification de votre localhost. Ce qui vous permettra de travailler en https sur votre site web et assurez que votre application est protégée grâce à un certificat SSL.
![Step  1 - 7](https://github.com/aclerbois/MIC-Cookbook-Web/raw/master/resources/images/1-7.jpg)

## Hello World
![Step  1 - 8](https://github.com/aclerbois/MIC-Cookbook-Web/raw/master/resources/images/1-8.jpg)

[Étape précédente](https://github.com/aclerbois/MIC-Cookbook-Web/wiki/Étape-0---Télécharger-le-contenu-du-github) - 
[Étape suivante](https://github.com/aclerbois/MIC-Cookbook-Web/wiki/%C3%89tape-2-Mod%C3%A8le-et-persistance)