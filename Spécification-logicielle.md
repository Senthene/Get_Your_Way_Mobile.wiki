## Table des Matières

- [Présentation du projet](#présentation-du-projet)
- [Méthode d’implémentation](#méthode-d’implémentation)
- [Base de données](#base-de-données)
- [Version 1_Développement logiciel libre](#version-1_développement-logiciel-libre)
- [Version 2_Recherche et développement](#version-2_recherche-et-développement)
- [Conclusion](#conclusion)


## Présentation du projet

### Contexte	

Toute personne à déjà connu une situation de désorientation dans un immense bâtiment sans savoir où aller et sans même savoir comment sortir.

### Objectifs	

C'est là qu'intervient notre application "GET YOUR WAY". Cette application remplit le rôle du GPS indoor. Elle permet de se localiser à l’intérieur d'un bâtiment sans connexion internet. Plusieurs méthodes de localisation sont proposées pour que la personne se repère aussi précisément que possible. Et enfin via l'application l'utilisateur optimisera le temps de marche en utilisant le chemin le plus court pour aller à une destination (indiqué par l'utilisateur). 

### Opportunités	

Plusieurs opportunités s'offre à nous. Notre application n'est pas fermé à un type de bâtiment mais ouvert à tous (Aéroport, hôpitaux, gare...). Nous visons donc le monde entier. Et bien sûr il même si il existe des applications de se type sur le marché, aucune ne sort du lot pour dominer se marché.

## Méthode d’implémentation	

Pour commencer nous avons opté pour deux implémentations différentes :
- Partie WEB (insertion de la carte par l'administrateur du bâtiment)
- Partie MOBILE (GPS indoor)

### Choix des outils

Concernant l'application, au vu du temps qui nous été accordé pour développer l'application, nous avons décider d'utiliser une technologie déjà utilisée plutôt que d'en apprendre une nouvelle. Android Studio remplit le rôle du plateforme de développement. On déploie donc l'application sur la plateforme Android connu par toute l'équipe.
Mais nous envisageons d'arriver à terme de se projet en utilisant toutes les technologies pouvant être utiles à notre application. Et donc de déployer l'application sur deux plateforme ou même trois (Ios, Android, Windows) en utilisant un outil de développement cross plateforme. 

### Choix des langages	

Côté mobile le langage supporté par Android studio est le "JAVA". C'est pouquoi aussi nous utilisons cette outils, toute l'équipe maîtrise se langage.

## Base de données	

### Conception de base de donnée	

Le même schéma conceptuel que la base de données du serveur est utilisé pour permettre une mise à jour complète et bien sûr optimiser le temps de développement.
Le schéma joint à ce projet ([Schéma-Conceptuel](https://drive.google.com/open?id=0B8aMSCOAhduHbmJlZVpHR3hBRW8)) n'est pas la dernière version. Elle est modifiée pour s'adapter à nos nouveaux besoins (évolution, découverte d'une nouvelle technologie), notamment pour l'insertion d'une carte dans la base. 

### Choix de la base de donnée	

L'application fonctionne en mode hors ligne. L'utilisateur doit donc stocker toutes les cartes des bâtiment dans sont téléphone. Il nous fallait donc une base de données locale est légère. SQLITE remplit se rôle. Très simple utiliser et à mettre en place. Tout de même une Base sera présente sur le serveur pour permettre à l'utilisateur de télécharger de nouvelles cartes ou de mettre à jour ceux déjà téléchargées via une connexion internet requise.

## Version 1_Développement logiciel libre

### Objectifs

Cette première partie de développement avait pour but de trouver une technologie permettant d'insérer une carte et de récupérer les coordonnées pour pouvoir la redessiner sur le mobile (rôle de la partie WEB).

### Ce qui à était fait

La technologie trouver d'après nos recherche se base à l'origine d'un plan de bâtiment. "AUTOCAD", logicile permettant de dessiner un plan de bâtiment. Ce logiciel nous permettais d'extraire les données x et y d'une carte dans un fichier "csv.". Le partie web du projet convertissait les données en "json" pour l'insérer dans la base du serveur.
Pendant ce temps toute la partie implémentation de l'interface utilisateur mobile a été implémentée. Le mobile permettait également la lecture d'une position x et y stocké sur un QR code.

### Ce qui est à faire

- Création de la BDD locale
- Affichage de la carte
- Affichage de la position
- Calcul du plus court chemin
- Les requêtes sql permettant de manipuler la base
- connexion à la base de données du serveur pour récupérer une carte et alimenter la base interne.

## Version 2_Recherche et développement

### Objectifs

Cette deuxième partie de développement consisté en grande partie à l'affichage de la position de l'utilisateur sur une carte, dessiner cette carte en récupérant les coordonnées dans la base interne et enfin connecter la base de donnes locale à la base de données du serveur.

### Ce qui à était fait

Comme prévu toute la partir Base de données locale a été implémentée. Nous pouvions enfin afficher la position d'une personne sur la carte en la dessinant à partir des données récupérées à partir de cette base.
Les interfaces implémentées sont les suivants 
- L'interface "Recherche de bâtiment" (permettant de télécharger une carte)
- L'interface "Carte" (permettant d'afficher une carte, la position...)
- L'interface "Mes bâtiments" (permettant de supprimer ou de mettre à jour une carte)
- L'interface d'"Accueil" 

### Ce qui est à faire

Même si une grande partie du projet a été implémentée, il n'est pas fini. Après une amélioration en continu des méthodes utilisées pour le projet. Une nouvelle méthode d'insertion de carte a été envisagé, insérer une carte en "svg." cela permettait grandement d'alléger la base de données (l'ancienne méthode récupérée 3000 lignes de x et y pour une simple salle).
Côté mobile l'adaptation est donc nécessaire. Le schéma conceptuel devait être mise à jour mais aussi toute la partie code pour redessiner une carte de type svg. devait être implémenté.
Nous envisageons aussi de proposer d'autres méthodes de localisations autre que le QR code pour plus de précisions, ce que la triangulations du WIFI nous offrait pas.

	
## Conclusion

Pour conclure, ce projet est très enrichissant et intéressant. Nous avons une grande opportunités en développant ce projet. D'une partie pour l'innovation, d'une autre partie pour le côté recherche et développement. 
Nous comptant mener ce projet à termes en utilisant toutes les méthodes, outils et technologies, pour optimiser au maximum l'application.