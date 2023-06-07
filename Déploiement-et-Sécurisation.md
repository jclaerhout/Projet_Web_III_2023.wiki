# Déploiement
## Choix du serveur d'hébergement

Après quelques recherche sur les meilleurs solutions d'hébergement d'application web, la solution qui couvre le mieux nos besoin est le service [Vercel](https://vercel.com/home).  

Pourquoi?  
* Gratuit
* Facile à mettre en place
* Se gère avec GitHub

## Technique de déploiement

### Application

Voici un screenshot de notre dashboard Vercel.  
Après avoir créé un compte, il a simplement fallu crée un projet ou l'on à pu déployé notre frontend et notre backend.  

![image](https://github.com/jclaerhout/Projet_Web_III_2023/assets/115146900/332cb3bf-f4f7-4c76-9777-061b74de1a0e)

Voici comment l'ajout de projet se passe :  
Il suffit de lier son compte Github à son compte Vercel pour avoir accés à tout nos projet.  

![Capture d’écran 2023-06-07 162258](https://github.com/jclaerhout/Projet_Web_III_2023/assets/115146900/6af0c436-3d09-4102-ae03-0f06cd6edfa2)   

Ensuite il faut simplement nommé le projet et donné le directory racine.  
La branche 'main' est déployé par défaut mais il est possible de changer cela dans les paramètres du projet.  

![image](https://github.com/jclaerhout/Projet_Web_III_2023/assets/115146900/7d3a0f4d-8cf9-4d37-9bc8-a06c04f23dd0)  

L'on a effectué ces opérations pour le frontend et pour le backend et notre projet été en ligne!  
Le code est déployé/mis à jour lorsqu'il y a un nouveau commit sur la branche déployée.  

### Base de donnée  

Au départ nous utilisions une base de données MariaDb, mais nous nous sommes vite rendu compte que ça nous poserait problème pour le déploiement.
En effet, les plus connu propose souvent des hébergement pour PostgreSQL, Mysql et d'autre mais rarement MariaDb. Nous avons donc décidé de passer sur une base de données Mysql.  

Ensuite nous avons essayé AWS mais sans succès et nous somme tombé sur le service de google 'Google cloud SQL'.  
Il a fallu créer notre instance de base de données Mysql.  

Voici l'aperçu général de notre instance :  

![image](https://github.com/jclaerhout/Projet_Web_III_2023/assets/115146900/1885b3bb-7b38-4bb4-ab0e-4ab4ecc72c55)

Dans l'onglet 'base de donnés', nous avons créer notre base de données 'dev3'. Vous pouvez retrouver le script SQL de création de notre base de données [ici](https://github.com/jclaerhout/Projet_Web_III_2023/blob/deployement/Backend/db.sql)  

![Capture d'écran 2023-06-07 163729](https://github.com/jclaerhout/Projet_Web_III_2023/assets/115146900/aad86313-84df-489d-85a0-c916831e37c9)  

Ensuite, nous avons créer des utilisateurs.  

![image](https://github.com/jclaerhout/Projet_Web_III_2023/assets/115146900/f4417edc-8cba-4ce7-8409-8f32a415df7c)  

Et pour finir, nous avons suivi les étapes de connexion à la db grace à l'IP publique.  

![image](https://github.com/jclaerhout/Projet_Web_III_2023/assets/115146900/edef04b6-b71c-4edf-a756-f8bd59cfb6d0)

**A ce stade, notre application et notre base de données sont bien hébergées et opérationnelles ici : [Photo Pro](https://photo-pro.vercel.app/)**

# Sécurisation 
## Analyse de la sécurité

### Biens à protéger

[Quels sont les éléments importants qu'il faut absolument sécuriser? Pourquoi? Réfléchissez chaque fois en termes de disponibilité/confidentialité/intégrité.  Vous devriez au minimum aborder : 
- Le code, 
- la DB
- et le serveur. ]

### Risques

[Pour chaque élément, indiquez : 
  - quelles menaces risquent de l'impacter, 
  - avec quelle probabilité 
  - et quel impact de l'attaque qui résulterait de cette menace.  

Classez ces menaces en fonction du risque.]

* Code
> Erreurs de programmation

> Données privés visibles

> Accès aux pages privées

> Attaque par force brute

* Base de données

> Attaque par injection

> Fuite de données

> Suppression de données

* Serveur

> Déni de service


### Contre-mesures

[Pour chaque menace identifiée plus haut, quelle(s) contre-mesure(s) pourrait-on mettre en place?  Indiquez si vous l'avez implémentée ou non, et si oui : comment?  Décrivez brièvement les configurations mises en place.]

Le code de chacun est vérifié par tous les étudiants du groupe afin d'éviter les erreurs. De plus, nous avons utilisé ESLint afin d'avoir des notifications d'erreurs ou dangers.
La base de données est hébergée sur Google cloud, un service d'hébergement mondial et fiable. Le service proposé assure un protection physique, des pare-feu et des mesures contre le DDOS. Pour la connexion il propose un service de connexion à doubles facteurs.
Le serveur choisit est Vercel, un site fiable et sécurisé qui prend en charge les certificats SSL/TLS. Le site propose aussi une identification à deux facteurs.

### Suivi de la sécurisation

[Au quotidien, comment s'assurer que l'application n'est pas compromise?  Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? ]

Vercel propose une page de monitoring pour notre serveur.

## Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application?  Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ] 

## Cadre légal

### Contraintes légales

[Présentation des contraintes légales s'appliquant à votre application]

### Mise en oeuvre de ces contraintes

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet]

## Bilan de la sécurisation

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi?]



















































