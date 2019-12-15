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
"_Position","_PositionLiveraison","_Cible","_NomCible","_Description","_Taille","_Visibiliter"];
 0 : <tableau> | coordonné centrale de la mission
 1 : <tableau> | cordonné centrale de la position où l'otage sera considéré comme sauvé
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