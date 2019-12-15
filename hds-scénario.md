## Toutes les fonctions opérationnelles du module

**fnc_scenario_apprehender**

**fnc_scenario_collecter**

**fnc_scenario_detruire**

**fnc_scenario_otage**

**fnc_scenario_personnalisee**

**fnc_scenario_rejoindre**

**fnc_scenario_renfort**

**fnc_scenario_telecharger**

**fnc_scenario_voler**

**fnc_scenario_securiser**

***

**fnc_scenario_apprehender**
> Configure la tâche et les mécaniques nécessaire à l'appréhension du tango souhaité

```sqf
/*

 0 : <tableau> | coordonné centrale de la mission
 1 : <tableau> | cordonné centrale de la position où la cible sera considéré comme extraite
 2 : <objet>   | Le tango qui sera capturable
 3 : <texte>   | Nom de la cible
 4 : <texte>   | Description de la tâche
 5 : <entier>  | Taille du secteur de mission
 6 : <booleen> | Masquer ou Afficher les marqueurs affiché sur le carte (false ou true)

Exemple 
*/
[[4506.92,5729.59,0],[4506.92,5729.59,0],tango,"Jean-luc","Capturer Jean-Luc",100,false] spawn fnc_scenario_apprehender;
```

***

**fnc_scenario_collecter**
> Configure la tâche et les mécaniques nécessaire à collecter des objets

```sqf
/*

 0 : <tableau> | coordonné centrale de la mission
 1 : <tableau> | Liste des objets à collecter
 2 : <texte>   | Nom des objets
 3 : <texte>   | Nom des objets à collecter qui sera affiché en tâche
 4 : <texte>   | Description de la tâche
 5 : <entier>  | Taille du secteur de mission
 6 : <booleen> | Masquer ou Afficher les marqueurs affiché sur le carte (false ou true)

Exemple 
*/
[[4506.92,5729.59,0],[doc_0,doc_1],"Les documents","Collecter les documents",100,false] spawn fnc_scenario_collecter;
```

***

**fnc_scenario_detruire**
> Configure la tâche et les mécaniques nécessaire à détruire des objets

```sqf
/*

 0 : <tableau> | coordonné centrale de la mission
 1 : <tableau> | Liste des objets à collecter
 2 : <texte>   | Nom des objets
 3 : <texte>   | Nom des objets à détruire qui sera affiché en tâche
 4 : <texte>   | Description de la tâche
 5 : <entier>  | Taille du secteur de mission
 6 : <booleen> | Masquer ou Afficher les marqueurs affiché sur le carte (false ou true)

Exemple 
*/
[[4506.92,5729.59,0],[voiture_0,voiture_1],"Voitures","Détruire les voitures",100,false] spawn fnc_scenario_detruire;
```

***

**fnc_scenario_otage**
> Configure la tâche et les mécaniques nécessaire à libérer et sauver des otages

```sqf
/*

 0 : <tableau> | coordonné centrale de la mission
 1 : <tableau> | coordonné ou les otages seront considérés sauvés
 2 : <tableau> | Liste des personnage à sauver
 3 : <texte>   | Nom du groupe d'otages affiché par la tâche
 4 : <texte>   | Description de la tâche
 5 : <entier>  | Taille du secteur de mission
 6 : <booleen> | Masquer ou Afficher les marqueurs affiché sur le carte (false ou true)

Exemple
*/
[[4506.92,5729.59,0],[4506.92,5729.59,0],[coco_1,coco_2],"Les otages","Libérer les otages",100,false] spawn fnc_scenario_otage;
```

***

**fnc_scenario_personnalisee**
> Configure la tâche et les mécaniques nécessaire pour créer une tâche personnalisée.

```sqf
/*

 0 : <tableau> | coordonné centrale de la mission
 1 : <trigger> | Nom du trigger en jeux qui sera surveillé pour la réussite de la tâche
 2 : <trigger> | Nom du trigger en jeux qui sera surveillé pour l'échec de la tâche
 3 : <texte>   | Nom de la tâche à exécuter
 4 : <texte>   | Description de la tâche
 5 : <entier>  | Taille du secteur de mission
 6 : <booleen> | Masquer ou Afficher les marqueurs affiché sur le carte (false ou true)

Exemple
*/
[[4506.92,5729.59,0],trigger_0,trigger_1,"Interdire secteur","Interdire le secteur pendant 10s",100,false] spawn fnc_scenario_personnalisee;
```

***

**fnc_scenario_rejoindre**
> Configure la tâche et les mécaniques nécessaire pour créer une tâche de jonction.

```sqf
/*

 0 : <tableau> | coordonné centrale de la mission
 1 : <texte>   | Nom de la tâche (la position par exemple)
 2 : <texte>   | Description de la tâche
 3 : <entier>  | Taille du secteur de mission
 4 : <booleen> | Masquer ou Afficher les marqueurs affiché sur le carte (false ou true)

Exemple
*/
[[4506.92,5729.59,0],"Alpha","Atteindre alpha",100,false] spawn fnc_scenario_rejoindre;
```

***

**fnc_scenario_securiser**
> Configure la tâche et les mécaniques nécessaire pour créer une tâche de nettoyage.

```sqf
/*

 0 : <tableau> | coordonné centrale de la mission
 1 : <texte>   | Nom de la tâche (de la zone)
 2 : <entier>  | Taille du secteur de mission

Exemple
*/
[[4506.92,5729.59,0],"Alpha","Sécuriser alpha",200] spawn fnc_scenario_securiser;
```

***

**fnc_scenario_telecharger**
> Configure la tâche et les mécaniques nécessaire pour créer une tâche de téléchargement de données.

```sqf
/*

 0 : <tableau> | coordonné centrale de la mission
 1 : <objet>   | L'objet qui sera piratable (un seul objet)
 2 : <texte>   | Nom de la tâche (des données)
 3 : <texte>   | Description (des données)
 4 : <entier>  | Taille du secteur de mission
 5 : <booleen> | Masquer ou Afficher les marqueurs affiché sur le carte (false ou true)

Exemple
*/
[[4506.92,5729.59,0],Ordinateur,"Données","Télécharger les données",100,false] spawn fnc_scenario_telecharger;
```

***

**fnc_scenario_voler**
> Configure la tâche et les mécaniques nécessaire pour créer une tâche de larcin.

```sqf
/*
params ["_Position","_Cible","_NomCible","_Description"];

 0 : <tableau> | coordonné centrale du lieu de livraison
 1 : <objet>   | L'objet à subtiliser (un seul objet)
 2 : <texte>   | Nom de la tâche (de l'objet)
 3 : <texte>   | Description

Exemple
*/
[[4506.92,5729.59,0],Camion_0,"Un camion","Voler le camion"] spawn fnc_scenario_voler;
```

***