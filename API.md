# Description
Notre API utilise plusieurs ressources : Users, Relations, Pictures

## Users
Méthode HTTP | Route | Description
-- | -- | --
GET | /users | Récupérer la liste de tous les utilisateurs
GET | /users/:id | Récupérer un utilisateur sur base de son identifiant
POST | /users | Créer un nouvel utilisateur
PUT | /users/:id | Mettre à jour les informations d'un utilisateur existant en fonction de son identifiant
DELETE | /users/:id | Supprimer un utilisateur sur base de son identifiant


## Relations
Méthode HTTP | Endpoint | Description
-- | -- | --
GET | /users/:id/followers | Récupère la liste des utilisateurs qui suivent l'utilisateur avec l'identifiant spécifié
GET | /users/:id/following | Récupère la liste des utilisateurs que l'utilisateur avec l'identifiant spécifié suit
POST | /users/:id/follow | Ajoute un utilisateur en tant que follower de l'utilisateur avec l'identifiant spécifié
DELETE | /users/:id/unfollow | Supprime la relation de suivi entre l'utilisateur et l'utilisateur avec l'identifiant spécifié

## Pictures
Méthode HTTP | Endpoint | Description
-- | -- | --
GET | /users/:id/pictures | Récupère toutes les images associées à un compte user
GET | /users/:id/pictures/:id | Récupère les détails de l'image d'un compte user sur base de son identifiant 
GET | /users/:id/pictures/:id/comments | Récupère les commentaires de l'image d'un compte user sur base de son identifiant spécifié
GET | /pictures/:id/likes | Récupère les likes de l'image avec l'identifiant spécifié
GET | /pictures/:id/categories | Récupère les catégories de l'image avec l'identifiant spécifié
POST | /users/:id/pictures | Ajoute une nouvelle image à la collection d'un compte user spécifié
PUT | /pictures/:id | Met à jour l'image avec l'identifiant spécifié
DELETE | /pictures/:id | Supprime l'image avec l'identifiant spécifié





[Explication des choix de conception de l'API : Principes de nommage, technologie utilisée, outils,...]

[Lien vers la liste des endpoints documentés](https://github.com/EphecLLN/Dev-Web-2023/wiki/Documentation-de-l'API)

[ Pour rappel : 



# Les choix de conception de l'API sont expliqués sur le Wiki :    
Ressources exposées, choix de nommage, technologie utilisée… Les noms et conventions utilisés sont cohérents.
# La documentation de l'API est accessible depuis le Wiki.  Elle est claire et bien organisée.    
# "Pour chaque ressource, une section détaille :    
  - la description de la ressource
  - les endpoints associés et les méthodes pour y accéder
  - les éventuels paramètres disponibles
  - un exemple de requête
  - un exemple de réponse"
# L'API respecte globalement les principes REST      
Node Express est un framework open-source pour le développement d'applications Web en JavaScript basé sur Node.js. Il fournit des fonctionnalités pour la création d'API Web RESTful, la gestion des routes, la gestion des middlewares et la manipulation des requêtes et réponses HTTP. Node Express respecte les principes de REST en utilisant les routes pour mapper les méthodes HTTP à des fonctions de middleware/contrôleur pour manipuler les ressources de l'application.         
# Le groupe peut présenter un exemple fonctionnel de endpoint de l'API (par ex. avec curl).  Tous les étudiants peuvent en expliquer le fonctionnement.     
# Le groupe utilise un outil adéquat dédié pour tester son API lors du développement      
Swagger respecte ces principes en permettant aux développeurs de décrire leurs API de manière claire et précise. Les descriptions des API Swagger incluent des informations sur les méthodes HTTP, les URI, les formats de réponse et bien plus encore. Cela permet aux clients d'interagir avec l'API de manière uniforme, respectant ainsi les principes REST.