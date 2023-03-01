# Liste des utilisateurs

_[La descriptions des différents types d'utilisateurs de l'application, par exemple :
]_
* Administrateur : Gestion des utilisateurs et de ce qui est posté sur le site 

* Utilisateur connecté : Utilisateur qui a donné ses coordonnées et qui peut poster des photos et interagir avec les autres utilisateurs

* Utilisateur : Utilisateur non connecté au site, il peut juste voir les photos que les utilisateurs connectés ont posté et faire des recherches

# User Stories

_[Toutes les User Stories utiles pour réaliser l'application._
_Elles doivent être nommées comme demandées et TRIEES PAR ORDRE DE PRIORITE, chacune avec un code/numéro unique._
_Les plus prioritaire doivent être bien décrites comme demandée._
_ATTENTION : si vous désirez décrire, voire même encoder les user story ailleurs dans un outil par exemple, il faut **mettre ici le lien** pour y accéder.]_

_[Pour les US persos : Indiquer le nom de l'étudiant responsable]_

Exemple format US:  
***
### **US 1 : Accueil**  -- Victoire

- En tant qu'utilisateur je souhaite avoir accès à la page d'accueil afin d'y voir un résumé des informations de la plante actuellement plantée dans notre pot.


<details><summary>Détails</summary>

<p>

<ins>Description</ins> :

* **Étape 1 (mode visiteur)** <br>

Si nous ne sommes pas identifiés (voir User Story 11), nous arrivons sur la page chargée avec le Component _HomeNotConnected_. On y voit la structure de base du design de la page sauf qu'il n'y a aucune information affichée. Un élément Texte sera affiché en plus : "Veuillez vous connecter".

 <p align="center">
   <img align="center" src="https://github.com/VictoireMichel/integration_frontend/blob/newDevOps/Wiki/ScreenUS1-e1.jpg">
<p/>


* **Étape 2** <br>

Si nous somme identifiés (voir User Story 11) mais que nous n'avons pas de pot connecté à notre compte (voir User Story 5) alors nous arrivons sur la page chargée avec le Component _HomeConnectedWithoutPot_. On y voit les mêmes informations que pour l'étape 1 mais également les 3 *Circle Progress Bar* qui, elles, sont initialisées à vide comme aucune donnée n'y est connectée. On y voit également un bouton "Ajouter une plante" qui lui, renvoie vers la liste de plantes (Voir User Story 3), afin de sélectionner le type de plante qu'on souhaite planter.

 <p align="center">
   <img align="center" src="https://github.com/VictoireMichel/integration_frontend/blob/newDevOps/Wiki/ScreenUS1-e2.jpg">
<p/>


* **Étape 3** <br>

Une fois que nous sommes identifiés (Voir User Story 11) et que nous avons connecté notre pot à notre compte (voir User Story 5) alors nous arrivons sur cette page qui est la principale. Elle est chargée grâce au Component _HomeConnectedWithPot_. Cette page ne servira que dans le but d'afficher des informations. 

1. On y verra une **image** de notre plante ainsi que son **nom**, ses taux d'**humidité** et de **luminosité** et depuis combien de **temps** elle est plantée. 

  Ces informations sont directement récupérées de la base de données et affichées dynamiquement dans des *Circle Progress Bar* (voir tips de cette US).

  i. En ce qui concerne les **taux,** on les récupère via la requête à l'api suivante : "[https://pi2-ephec.herokuapp.com/data/last?potId=1](https://pi2-ephec.herokuapp.com/data/last?potId=1)". La valeur de l'id change en fonction du pot dont on veut les données.  (Voir tips de cette US pour l'utilisation)

  ii. Au niveau de l'**âge**, on le récupère en faisant la requête à l'api suivante : "[https://pi2-ephec.herokuapp.com/pots/user?userId=1](https://pi2-ephec.herokuapp.com/pots/user?userId=1)". La valeur de l'id change en fonction du pot dont on veut les données.  (Voir tips de cette US pour l'utilisation)

  iii. Pour l'**image**, Elle est affichée selon l'id qui est récupéré dans la requête à l'api : [https://pi2-ephec.herokuapp.com/plants/all](https://pi2-ephec.herokuapp.com/plants/all). (Voir tips de cette US pour l'utilisation)

Lors du chargement de ces données, une animation de chargement est aperçue en attendant que l'application récupère et affiche les informations venant de la base de données via l'api. (Voir tips de cette US)

 <p align="center">
   <img align="center" src="https://github.com/VictoireMichel/integration_frontend/blob/newDevOps/Wiki/ScreenUS1.png?raw=true">
<p/>

2. En dessous de tout ça, se trouve un **bouton** *Plus d'infos* qui lui est une navigation vers une autre fenêtre qui est celle de la User Story 2. 
Lorsqu'on clique sur celui-ci, on est directement redirigé vers cette nouvelle fenêtre (component *MyPlantInfo*) qui affiche les informations de notre plante de manière plus détaillées.

<ins>Tips pour mener à bien le développement</ins> :

* Pour utiliser les _**Circle Progress Bar**_ il faut d'abord les installer via la commande : `npm install --save react-native-progress-circle` <br>
-> Pour plus d'infos quant à leur utilisation : Voir [Liens Utiles](https://github.com/VictoireMichel/integration_frontend/wiki/Liens-utiles) dans le Wiki

* Pour les taux, chaque "objet data" contiendra les attributs nécessaires. Ici ce sont **dataLuminosity** et **dataHumidity** qu'il faudra utiliser. <br>
-> Exemple d'utilisation : <br>
 _< ProgressCircle percent={item.dataLuminosity} > **ou** < ProgressCircle percent={item.dataHumidity} >_

* Pour lâge, chaque "objet pot" contiendra l'attribut **dayCount**. C'est celui-ci qu'il faudra utiliser. <br>
-> Exemple d'utilisation : <br>
_< ProgressCircle percent={item.dayCount} >_

* Pour l'url de l'image, chaque "objet plante" à un attribut **picturePath**. Celui-ci doit être utilisé pour récupéré l'image souhaitée. <br>
-> exemple d'utilisation : _<Image source={{ uri:'http://51.77.203.95:3000/files/' + item.picturePath }} />_

* Pour l'animation de chargement, le Component _**ActivityIndicator**_ est utilisé.

* Afin de pouvoir personnaliser au mieux le **bouton** "Plus d'infos" : l'utilisation du Component _**TouchableOpacity**_ est fortement recommandée.


<ins>Critères d'acceptation</ins> :

* Étant donné que je suis sur la page, lorsque je ne suis pas connecté alors je vois un texte me demandant de me connecter.
* Étant donné que je suis sur la page, lorsque je suis connecté mais que je n'ai pas de pot connecté à mon compte alors j'ai la possibilité d'ajouter une plante en cliquant sur le bouton d'ajout qui me redirigera vers la liste de plantes.
* Étant donné que je suis sur la page, lorsque je suis connecté et que j'ai une plante dans mon pot connecté à mon compte alors je vois un résumé de l'état de ma plante.
* Étant donné que je suis sur la page, lorsque je clique sur le bouton plus d'infos alors je suis redirigé vers les détails de l'état de ma plante.
</p>

</details>  
***  

1. En tant qu'utilisateur je souhaite accéder au site afin de voir la description du site
2. En tant qu'utilisateur non connecté je souhaite pouvoir naviguer sur le site afin de d'accéder aux pages qui m'intéressent
3. En tant qu’utilisateur non connecté, je souhaiterais pouvoir visualiser le footer du site web afin d’avoir accès au sitemap, au logo ainsi qu’à des informations légales concernant le site
4. En tant qu’utilisateur non connecté, je souhaiterais me créer un profil personnel afin d’accéder au site web
5. En tant qu’utilisateur non connecté, je souhaiterais me connecter à mon profil utilisateur afin d’y accéder
6. En tant qu’utilisateur connecté, je souhaiterais pouvoir me déconnecter de ma session afin de protéger mes données personnelles
***
### **US 7 : Completion profil**  -- Julien

- En tant qu’utilisateur connecté, je souhaiterais ajouter mes informations personnelles afin de compléter mon profil

<details><summary>Détails</summary>

<p>

<ins>Description</ins> :

</p>

</details>

***
8. En tant qu’utilisateur connecté, je souhaiterais mettre en ligne des photos afin de compléter mon profil  
**Etudiant responsable : Maxence**
9. En tant qu’utilisateur connecté, j’aimerais pouvoir supprimer des photos sur mon profil personnel
10. En tant qu’utilisateur connecté, je souhaiterais créer une ou plusieurs galeries photo afin de grouper des photos liées à un thème précis sur mon profil  
**Etudiant responsable : Victor**
11. En tant qu'utilisateur connecté je souhaite pouvoir ajouter des photos sur mon profil afin de partager mon travail
12. En tant qu’utilisateur connecté, je souhaiterais suivre un profil utilisateur afin d’avoir accès au contenu de ce profil
13. En tant qu’utilisateur non connecté, je souhaite voir les photos des personnes suivies afin de me forger un avis
14. En tant qu’utilisateur non connecté, je souhaite pouvoir rechercher un utilisateur afin d’avoir des infos sur lui
15. En tant qu’utilisateur non connecté, je souhaite pouvoir rechercher tous les utilisateurs qui proposent des services aux alentours d’un lieu donné afin d’avoir les services proches de moi ou de mon besoin
16. En tant qu’utilisateur, je souhaite pouvoir rechercher des photos en fonction de filtres choisis afin de ne voir que les photos qui m’intéressent
17. En tant qu’utilisateur connecté, je souhaite pouvoir contacter un autre utilisateur connecté afin de lui poser des questions d’ordre pratiques et commerciales
18. En tant qu’administrateur, je souhaite que les photos qui sont postées sur le site soient vérifiées avant la mise en ligne afin que celles-ci respectent bien les conditions d’utilisation du site
19. En tant qu’administrateur, je souhaite recevoir une notification des photos signalées afin de vérifier la photo
20. En tant qu'utilisateur connecté je souhaite modifier les informations de mon profil afin de mettre à jour mes coordonnées, tarifs ou autre 

[Pour rappel :
 
- La page "Analyse des besoins" du wiki reprend la liste des User Stories, sous forme "en tant que …, je souhaite… afin de…
- Chaque titre d'US est associée à un lien vers sa description complète (sur le wiki ou le gestionnaire de tâches)
- Le nom de l'auteur de l'US est clairement indiqué dans le backlog
- Les US sont estimées en terme de valeur pour le client.
- Les US sont numérotées et prioritisées dans le backlog. Il faut pouvoir voir toutes les US dans une liste ordonnées.
- Les US contienne un titre de forme : "en tant que …"
- Un nombre significatif d'US parmi les plus prioritaires possèdent une description complète.
- Une US analysée comporte : un nom correct, une description textuelle claire et complète accompagnée de maquettes, les critères d'acceptation ( ainsi - qu'une découpe en tâche technique avant de l'implémenter).
- L'apparence de l'interface utilisateur de la US est précisée : emplacement/navigation, layout, maquettes, …
- Les dépendances techniques de la US sont précisées : prérequis, endpoints API, tables de la DB, librairies utilisées, …
- Les US sont estimées en terme de complexité (par exemple, durée estimée en heure)
- Les US sont bien découpées. (Une US devrait porter sur un ajout fonctionnel utile au client. Idéalement une US devrait pouvoir être implémentée en une journée.) ]