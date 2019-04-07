## Toutes les fonctions opérationnelles du module

> Fonction gérant l'ensemble des fonctions tactique. utilisations conseillé !

**fnc_tactique_plannification**

***

> génère un ou plusieurs groupes de soldat embarqué cherchant à se déployer sur la zone

**fnc_tactique_renfortterrestre** 

> génère un ou plusieurs groupes de soldat à pied + véhicules cherchant à attaquer une position

**fnc_tactique_contreattaque**

> génère un appui aérien (fonctionne avec les factions possédant des hélicos de combat

**fnc_tactique_appuihelico** 

> génère un hélicoptère de transport cherchant à déposer des troupes pour renforcement de la zone

**fnc_tactique_insertion**      


***

**fnc_tactique_plannification;**
> Fonction gérant l'ensemble des fonctions tactique. utilisations conseillé !

```sqf
/*
 0 : <tableau> | coordonner centre de la surveillance
 1 : <entier>  | taille en mètres de la la zone de surveillance
 2 : <entier>  | camps  (0<csat>,1<aaf>,2<usa>,3<fia>,4<afrique>,5<russe>,6<radicaliste>)
 3 : <entier>  | nombre minimum d'opération qui le système peut organiser
 4 : <entier>  | nombre maximum d'opération qui le système peut organiser

Exemple 
*/
[[4506.92,5729.59,0],500,6,3,5] spawn fnc_tactique_plannification;
```

***

**fnc_tactique_contreattaque**
> Fait apparaitre des troupes autour d'une position afin d'attaquer cette dernière

```sqf
/*
 0 : <tableau> | coordonner de la destination de l'attaque
 1 : <entier>  | nombre de groupe d'infanterie
 2 : <entier>  | nombre de véhicule
 3 : <entier>  | distance en mètres d'approche de l'infanterie
 4 : <entier>  | chiffre représentant le camps généré (0<csat>,1<aaf>,2<usa>,3<fia>,4<afrique>,5<russe>,6<radicaliste>)
 5 : <booleen> | vrai ou faux, la position est un marqueurs (false conseillé) 

Exemple 
*/
[[4502.1,5681.85,0],2,5,700,6,false] spawn fnc_tactique_contreattaque;
```

***

