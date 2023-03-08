# Architecture 

**Schéma représentant l'architecture de l'application Web**
![Screenshot from 2023-03-08 12-20-57](https://user-images.githubusercontent.com/49154360/223768137-0ab1b6f6-5ae6-41b8-b152-afcd2bce09dd.png?width=100&height=100)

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

**Comparaison avec Ruby et Django**

_Ruby:_ Ruby on Rails est un framework web basé sur le langage de programmation Ruby. Il est connu pour sa simplicité et sa rapidité de développement, car il est livré avec de nombreux outils et bibliothèques pour simplifier la création d'applications web.  
Cependant, comparé à Node.js/Express, Ruby on Rails est souvent considéré comme plus lent et plus gourmand en ressources. Cela peut être un problème si il faut gérer un grand volume de trafic oupour la création d'une application web qui nécessite beaucoup de traitement en temps réel.

_Django:_ Un framework web basé sur Python. Comme Ruby on Rails et Express, Django suit une architecture MVC(Modèle/Vue/Contrôleur) et offre des outils et des bibliothèques pour faciliter la création d'applications web. Il est également connu pour sa rapidité et sa capacité à gérer un grand volume de trafic.  
Cependant, comparé à Node.js/Express, Django peut être considéré comme plus restrictif en termes de personnalisation et de flexibilité. Il est également connu pour avoir une courbe d'apprentissage plus abrupte que Node.js/Express.  

_Sources:_ https://rubyonrails.org/, https://www.djangoproject.com/

2. Organisation du code  

![image](https://user-images.githubusercontent.com/115146900/223697627-b0593b4d-ab32-4b37-9d72-426b941fe872.png)  

[Présentation La structure/hiérarchie des fichiers et dossiers du code source du backend]

3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement  du backend

* Réception de la requête: Lorsqu'une requête est envoyée par le client (par exemple, en cliquant sur un bouton ou en soumettant un formulaire), le serveur la reçoit.  

* Routage: Le routeur Express traite la requête et la compare à la liste des routes définies dans l'application. Si une route correspond à la requête, Express exécute la fonction associée à cette route.  

* Traitement de la requête: La fonction peut effectuer différentes opérations, telles que la récupération de données à partir de la base de données, la validation de la saisie de l'utilisateur, etc.  

* Interaction avec la base de données: Si la fonction nécessite des données à partir de la base de données, elle envoie une requête à MariaDB pour récupérer ces données. MariaDB renvoie ensuite les données à l'application.  

* Traitement de la réponse: Une fois que toutes les opérations nécessaires sont effectuées, l'application construit une réponse en utilisant les données et envoie la réponse au client.

* Réponse: Le client reçoit la réponse et peut afficher les données à l'utilisateur.

# Base de données 

**MariaDB**

1. Justification du choix  

En choisissant MariaDB comme système de gestion de base de données, Nous avons opté pour une solution open source très performante et fiable. MariaDB est une base de données relationnelle compatible avec MySQL, qui est largement utilisée dans le monde entier pour les applications web. Elle offre de nombreuses fonctionnalités avancées, telles que la réplication en temps réel, la montée en charge horizontale et la sécurité renforcée.  

_Source:_ https://mariadb.org/  

2. Diagrammes

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]

![image](https://user-images.githubusercontent.com/75579209/223769431-ceb9b038-20ea-406c-b260-3c7641743429.png)

## Tables

* User : une par utilisateur avec ses informations générales
* Pictures : une par image posté sur le site et liée à l'utilisateur ainsi qu'aux filtres appliqués dessus
* Comments : table des commentaires qui est liée à l'utilisateur ayant écrit le commentaire ainsi que la photo commentée
* Filter_picture : table liant les filtres aux images, car il peut y en avoir plusieurs par images
* Filter : table des filtres, avec le nom et la description
* Likes : table liant l'utilisateur ayant fait un like et l'image likée
* Follower : table pour les utilisateurs suivi, reprenant l'utilisateur ainsi que celui qu'il suit
