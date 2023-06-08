# Bilan des implémentations individuelles d'US

## US perso Julien Claerhout

### 1. Analyse de la US individuelle

* [lien vers la description de la US](https://github.com/jclaerhout/Projet_Web_III_2023/wiki/Backlog#us-7--completion-profil-----julien)

### 2. Présentation de la US individuelle

* [lien vers la vidéo de présentation sur Teams](https://url_to_fill)  
Pas de vidéo à faire Pour Mr. Noël

### 3. Bilan

**Qualité de la réalisation**

En se basant sur l'analyse de l'US individuelle, la qualité de la réalisation est bonne car l'implémentation couvre à 100% et mêmes un peu plus ses spécificités.
En effet, je suis allé un peu plus loin en utilisant de l'auto-complétions de champ d'adresse. Pour cela j'ai du utilisé l'API google places.

**Difficultés rencontrées**  

J'ai eus des difficulté à importer l'api google sur le projet. Surtout car il y a plusieurs façon différentes.  
Au final, j'ai choisis de l'utiliser avec un module de notre framework frontend qui est Vue simplement car cette solution marchait.  
Le module s'appelle 'vue-google-autocomplete'.

## US perso Victor Cotton

### 1. Analyse de la US individuelle

* [lien vers la description de la US](https://github.com/jclaerhout/Projet_Web_III_2023/wiki/Backlog#us-10--cr%C3%A9ation-galerie-photo-----victor)
* [lien vers le document excel de checklist sur Teams](https://url_to_fill)
Pas de vidéo à faire Pour Mr. Noël

### 2. Présentation de la US individuelle

* [lien vers la vidéo de présentation sur Teams](https://url_to_fill)

### 3. Bilan
**Qualité de la réalisation**

En se basant sur l'analyse de l'US individuelle,l'US implémentée dans le cadre ce projet répond aux critères établis. Cette US est fonctionnelle.

**Difficultés rencontrées**  
Il n'y pas eu de réelles difficultées lors de ce projet, à part l'utilisation du CSS qui fut été assez capricieuse. De plus, j'aurais aimé aller plus loins dans le développement de ce projet, en permettant de rendre ce projet de plateforme photos 100% fonctionnelle.

J'ai eus des difficulté à importer l'api google sur le projet. Surtout car il y a plusieurs façon différentes.  
Au final, j'ai choisis de l'utiliser avec un module de notre framework frontend qui est Vue simplement car cette solution marchait.  
Le module s'appelle 'vue-google-autocomplete'.

## US perso Maxence Demaiffe étudiant 3   

### 1. Analyse de la US individuelle

* [lien vers la description de la US](https://github.com/jclaerhout/Projet_Web_III_2023/wiki/Backlog#us-8--mettre-en-ligne-des-photos-sur-son-profil-personnel-----maxence)   

### 2. Présentation de la US individuelle

* [lien vers la vidéo de présentation sur Teams](https://url_to_fill)  
Pas de vidéo à faire Pour Mr. Noël

### 3. Bilan

**Qualité de la réalisation**

En se basant sur l'analyse de l'US individuelle, la qualité de la réalisation n'est pas très bonne car j'ai eu beaucoup de problèmes.   
En effet, je suis allé un peu plus loin dans le choix pour stocker les photos et les récupérer.   
**Difficultés rencontrées**  

J'ai eus des difficulté avec le stockage de photo dans des dossiers et beaucoup de problèmes avec la récupération de photos en fonction du ´id_user´ de l'utilisateur connecté et des photos qu'il possède.

## US perso étudiant 4 Misson Oscar

### 1. Analyse de la US individuelle

* [lien vers la description de la US](https://github.com/jclaerhout/Projet_Web_III_2023/wiki/Backlog#us-13--recherche-dutilisateur-----oscar)

### 2. Présentation de la US individuelle

Pas de vidéo requise

### 3. Bilan

L'US semble complète, la barre de recherche fonctionne et un système a été mit en place afin de supprimer les doublons lors d'une recherche d'un utilisateur ou d'un email : 

![image](https://github.com/jclaerhout/Projet_Web_III_2023/assets/75579209/2b6ac8f2-51f6-4d80-aab7-02322fc16bbb)


La barre de recherche est accessible pour les utilisateur non connectés ainsi que les utilisateur connectés.
Des tests end to end ont été réalisés afin de vérifier l'affichage ainsi que la redirection vers le profil de l'utilisateur recherché.

La mise en place dans le frontend fut un peu compliqué, l'architecture choisie et le langage Vue étant une découverte, la mise en place de la barre de recherche en tant que composant posait problème. J'ai du adapter le tout et implémenter la barre de recherche dans le App.vue afin d'avoir une recherche ne déplaçant pas tous les composants du site.

La requête SQL fut aussi un point important du travail car celle-ci prend les données sur plusieurs tables et fait un CASE.


