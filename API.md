# Description
Notre API utilise plusieurs ressources : USERS, RELATIONS, PHOTOS

**Users**
Méthode HTTP | Route | Description
-- | -- | --
GET | /users | Récupérer la liste de tous les utilisateurs
GET | /users/:id | Récupérer un utilisateur sur base de son identifiant
POST | /users | Créer un nouvel utilisateur
PUT | /users/:id | Mettre à jour les informations d'un utilisateur existant en fonction de son identifiant
DELETE | /users/:id | Supprimer un utilisateur sur base de son identifiant


**Relations**
Méthode HTTP | Endpoint | Description
-- | -- | --
POST | /users/:id/follow | Ajoute un utilisateur en tant que follower de l'utilisateur avec l'identifiant spécifié
DELETE | /users/:id/unfollow | Supprime la relation de suivi entre l'utilisateur et l'utilisateur avec l'identifiant spécifié
GET | /users/:id/followers | Récupère la liste des utilisateurs qui suivent l'utilisateur avec l'identifiant spécifié
GET | /users/:id/following | Récupère la liste des utilisateurs que l'utilisateur avec l'identifiant spécifié suit





# Photos

[Explication des choix de conception de l'API : Principes de nommage, technologie utilisée, outils,...]

[Lien vers la liste des endpoints documentés](https://github.com/EphecLLN/Dev-Web-2023/wiki/Documentation-de-l'API)

[ Pour rappel : 



- Les choix de conception de l'API sont expliqués sur le Wiki : Ressources exposées, choix de nommage, technologie utilisée… Les noms et conventions utilisés sont cohérents.
- La documentation de l'API est accessible depuis le Wiki.  Elle est claire et bien organisée. 
- "Pour chaque ressource, une section détaille : 
  - la description de la ressource
  - les endpoints associés et les méthodes pour y accéder
  - les éventuels paramètres disponibles
  - un exemple de requête
  - un exemple de réponse"
- L'API respecte globalement les principes REST
- Le groupe peut présenter un exemple fonctionnel de endpoint de l'API (par ex. avec curl).  Tous les étudiants peuvent en expliquer le fonctionnement.  
- Le groupe utilise un outil adéquat dédié pour tester son API lors du développement]