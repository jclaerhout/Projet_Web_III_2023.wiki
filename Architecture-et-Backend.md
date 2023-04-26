# Architecture 

**Schéma représentant l'architecture de l'application Web**  

![Architecture du projet](https://user-images.githubusercontent.com/49154360/223783861-db1212a2-cc36-40d8-a315-8893733ede87.png)

* Ajouter service externes comme unsplash, google maps
* Ajouter la norme HTTPS

**Explication textuelle du schéma**  

Lorsqu'un utilisateur interagit avec l'application Vue.js, celle-ci envoie des requêtes HTTP vers le backend Node.js. Ces requêtes sont traitées par le serveur Express, qui utilise le pilote Node.js MariaDB pour accéder à la base de données MariaDB et exécuter des requêtes SQL.

Le serveur Express peut avoir des middlewares pour effectuer des opérations telles que la validation de données, la vérification d'authentification, etc.

Lorsque le serveur Express a terminé de traiter la requête, il renvoie une réponse HTTP au client, qui peut inclure des données au format JSON, XML ou tout autre format pris en charge par le client. Le client utilise ensuite ces données pour mettre à jour l'interface utilisateur.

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

2. Code SQL de création de la base de données 

```
CREATE TABLE IF NOT EXISTS Categories (
	id INT NOT NULL auto_increment,
	name VARCHAR(50) NOT NULL UNIQUE,
	description VARCHAR(500),

	PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS Users (
	id INT NOT NULL auto_increment,
	name VARCHAR(50) NOT NULL,
	firstname VARCHAR(50) NOT NULL,
	email VARCHAR(255) NOT NULL UNIQUE,
	password VARCHAR(255) NOT NULL,
	location VARCHAR(50) NOT NULL,
	job VARCHAR(255) NOT NULL,
	
	PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS Roles (
	id INT NOT NULL auto_increment,
	name VARCHAR(50) NOT NULL UNIQUE,
	description VARCHAR(500),

	PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS Pictures (
	id INT NOT NULL auto_increment,
	id_user INT NOT NULL,
	link VARCHAR(255) NOT NULL UNIQUE,
	description VARCHAR(500),

	PRIMARY KEY (id),
	FOREIGN KEY (id_user) REFERENCES Users(id)
);

CREATE TABLE IF NOT EXISTS Relations (
	id_follower INT,
	id_followed INT,

	PRIMARY KEY (id_follower, id_followed),
	FOREIGN KEY (id_follower) REFERENCES Users(id),
	FOREIGN KEY (id_followed) REFERENCES Users(id)
	
);

CREATE TABLE IF NOT EXISTS Comments (
	id INT NOT NULL auto_increment,
	id_user INT NOT NULL,
	id_picture INT NOT NULL,
	DATE TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
	
	PRIMARY KEY (id),
	FOREIGN KEY (id_user) REFERENCES Users(id),
	FOREIGN KEY (id_picture) REFERENCES Pictures(id)
);

CREATE TABLE IF NOT EXISTS Likes (
	id_user INT NOT NULL,
	id_picture INT NOT NULL,

	PRIMARY KEY (id_user, id_picture),
	FOREIGN KEY (id_user) REFERENCES Users(id),
	FOREIGN KEY (id_picture) REFERENCES Pictures(id)
);

CREATE TABLE IF NOT EXISTS Users_Roles (
	id_user INT NOT NULL,
	id_role INT NOT NULL,

	PRIMARY KEY (id_user, id_role),
	FOREIGN KEY (id_user) REFERENCES Users(id),
	FOREIGN KEY (id_role) REFERENCES Roles(id)
);

CREATE TABLE IF NOT EXISTS Categories_Pictures (
	id_categorie INT NOT NULL,
	id_picture INT NOT NULL,

	PRIMARY KEY (id_categorie, id_picture),
	FOREIGN KEY (id_categorie) REFERENCES Categories(id),
	FOREIGN KEY (id_picture) REFERENCES Pictures(id)
);
```

Diagramme ER   

![Diagramme-ER](https://user-images.githubusercontent.com/115147258/226885340-0b37cd73-7456-47bf-916c-a0faaf7b628c.png)

3. Diagrammes

**Entité Association**

![image](https://user-images.githubusercontent.com/75579209/225572615-e8904141-c3c1-4b3f-8f0c-9c74f13562d4.png)

**Entité Relationnelle**

![image](https://user-images.githubusercontent.com/75579209/226884422-b1c5c294-8467-492b-b773-08f5a1807a6c.png)


4. Description Tables

* User : une par utilisateur avec ses informations générales
> User_id : l'id de l'utilisateur, unique à chaque compte  
> User_name : le nom de l'utilisateur  
> User_firstname : le prénom de l'utilisateur  
> User_email : l'adresse mail de l'utilisateur 
> User_password : mot de passe de l'utilisateur 
> User_location : l'emplacement de l'utilisateur, ce n'est pas un emplacement en temps réel  
> User_level : le "niveau" de l'utilisateur, si c'est un photographe professionnel ou amateur  
> User_role : le rôle de l'utilisateur, un booléen pour savoir si l'utilisateur est admin ou pas  
* Pictures : une par image posté sur le site et liée à l'utilisateur ainsi qu'aux filtres appliqués dessus  
> Pictures_id : l'id de l'image, unique à chaque image  
> User_id : l'id de l'utilisateur qui a posté la photo  
> Picture_link : le lien de l'image pour la retrouver sur le serveur  
> Picture_description : Description de l'image faite par l'utilisateur  

