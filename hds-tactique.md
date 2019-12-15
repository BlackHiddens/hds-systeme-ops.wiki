## Toutes les fonctions opérationnelles du module

**fnc_tactique_plannification**

**fnc_tactique_renfortterrestre** 

**fnc_tactique_contreattaque**

**fnc_tactique_appuihelico** 

**fnc_tactique_insertion**      

> Pour rappel, les camps sont identifiés par des numéro allant de 0 à 7

> 0 csat,1 aaf ,2 usa(rhs),3 fia,4 afrique(project opfor) ,5 russe(rhs),6 radicaliste(project opfor)

***

**fnc_tactique_plannification**
> Fonction gérant l'ensemble des fonctions tactique. utilisations conseillé !

```sqf
/*
 0 : <tableau> | coordonner centre de la surveillance
 1 : <entier>  | taille en mètres de la zone de surveillance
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

**fnc_tactique_appuihelico**
> Fait apparaitre un hélicoptère de combat selon la faction patrouillant dans le secteur

```sqf
/*
 0 : <tableau> | coordonner de la destination de l'attaque
 1 : <entier>  | Distance d'approche et de patrouille
 2 : <entier>  | Camps généré (0<csat>,1<aaf>,2<usa>,3<fia>,4<afrique>,5<russe>,6<radicaliste>,7<état_islamique>)

Exemple 
*/
[[4502.1,5681.85,0],300,0] spawn fnc_tactique_appuihelico;
```

***

**fnc_tactique_insertion**
> Fait apparaitre des renfort héliporté selon la faction qui auront pour objectif "rechercher et détruire"

```sqf
/*
 0 : <tableau> | coordonner de la destination de l'attaque
 1 : <entier>  | Distance d'approche
 2 : <entier>  | Camps généré (0<csat>,1<aaf>,2<usa>,3<fia>,4<afrique>,5<russe>,6<radicaliste>,7<état_islamique>)

Exemple 
*/
[[4502.1,5681.85,0],300,0] spawn fnc_tactique_insertion;
```

***

**fnc_tactique_renfortterrestre**
> Généré un véhicules de transport remplis de soldats selon la faction passée en paramètre.

```sqf
/*
 0 : <tableau> | coordonner de la destination de l'attaque
 1 : <entier>  | Distance d'approche
 2 : <entier>  | Camps généré (0<csat>,1<aaf>,2<usa>,3<fia>,4<afrique>,5<russe>,6<radicaliste>,7<état_islamique>)

Exemple 
*/
[[4502.1,5681.85,0],300,0] spawn fnc_tactique_renfortterrestre;
```