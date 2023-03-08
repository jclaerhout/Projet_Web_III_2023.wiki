# Architecture 

_[Schéma représentant l'architecture de l'application Web]_

_[Explication textuelle du schéma]_

_[ Toute information technique utile au projet.]_

[ Pour rappel :

- Le wiki contient un schéma de l'architecture du projet, représentant les différents éléments qui interagissent.  Le schéma est clair et légendé. 
- Le schéma d'architecture est accompagné d'un texte explicatif indiquant comment les éléments interagissent. 
- Sur base du schéma, le texte explique comment les demandes des clients sont traitées, depuis l'action de l'utilisateur jusqu'à l'effet de cette action sur la page web, en passant par les différents éléments du backend.  
]

# Backend

**NodeJs/Express**

1. Justification du choix 

NodeJs est un environnement d'exécution JavaScript côté serveur qui permet de créer des applications web rapidement et efficacement. Il utilise une architecture orientée événements et non bloquante, ce qui le rend très performant et adapté aux applications en temps réel.
De plus, en utilisant NodeJs avec Express, nous avons choisi un framework très populaire et largement utilisé pour la création d'applications web. Il offre de nombreuses fonctionnalités, telles que la gestion des routes, la gestion des erreurs, la création de middlewares, ainsi que la possibilité d'ajouter des extensions et des modules tiers. Express est également facile à apprendre et à utiliser, ce qui nous permettra de développer rapidement notre application.  

_Sources:_ https://nodejs.org/en/docs/, https://expressjs.com/fr/  

2. Organisation du code

[Présentation La structure/hiérarchie des fichiers et dossiers du code source du backend]

3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

[Explication du fonctionnement du backend.  Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

# Base de données 

**MariaDB**

1. Justification du choix  

En choisissant MariaDB comme système de gestion de base de données, Nous avons opté pour une solution open source très performante et fiable. MariaDB est une base de données relationnelle compatible avec MySQL, qui est largement utilisée dans le monde entier pour les applications web. Elle offre de nombreuses fonctionnalités avancées, telles que la réplication en temps réel, la montée en charge horizontale et la sécurité renforcée.  

_Source:_ https://mariadb.org/  

2. Diagrammes

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]
