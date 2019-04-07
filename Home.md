# Le hiddens-système-opération (hds-ops)

Ce projet est un framework de développement arma 3. il permet d'éditer et de développer des missions complexe et scénariser en un temps record. Grace à cela, il est possible de se concentrer sur les détails du scénario et non sur la technique et les limites du possible.

hds-ops fonctionne en synergie avec les sous projet ci-dessous appelé **modules**

### hds-tactique
> Ce module regroupe plusieurs fonctions ayant pour but de commander les troupes d'IA. il déclenche des évènements comment une demande de renfort terrestre ou encore un appui aérien si la faction le permet.

### hds-missions
> Ce module regroupe plusieurs fonctions ayant pour but de gérer la création de mission automatique. en utilisant les autres modules pour le faire, il peux créer une missions de toutes pièce sans avoir besoin d'éditer votre mission.

### hds-occupations
> Ce module regroupe plusieurs fonctions ayant pour but de générer de l'occupation sur zone. Cela va du civil au personnel dangereux. Il travail en synergie avec les autres modules afin d'affiner ses performance et ses possibilités.

### hds-occupations
> Ce module regroupe plusieurs fonctions ayant pour but de vous permettre de créer un scénario très détaillés. il possible aussi l'un des fichiers les plus important. int-scenario.sqf qui sera littéralement votre feuille d'instruction pour créer lé déroulement de votre scénario ou et opération. 

***

# Où commencer ?

> Par l'installation !

Afin d'installer le script, vous devez déposer le contenu du dossier **hds-ops** à la racine du dossier de votre mission. Voilà le script est prêt à interagir avec votre mission.

# Interagir comment ?

> Puis le paramétrer

**hds-ops** doit être avant toutes choses configuré selon la mission que vous préparer.
Cela se fera via le fichier **mes-parametres.sqf** qui se situe à la racine du dossier arma 3.
Voici comment ce présente le fichier et ce qui vous concerne


```sqf
//Mes outils
hdsversion = "hdss-ops.alpha";
hdsnombase = ["hdss-ros-base"];  //placer un marqueur sur votre base afin qu'elle soit prise en compte par le script
hdssysteme = false;
//Tous mes objets scriptés
lelieuestunvehicule = false;              //Le lieu médical est un véhicule ? sinon c'est un lieu
sontdeslieudesoin = [soins];            //Liste des objets qui sont des lieux de soins
sontdesarsenales = [];          //Liste des objets qui sont des arsenales
sontdespostesdecommunications = [];
estungarage = [];

sontdesmanageurs = ["chef_one","chef_two"];
sontdesexpertcoms = ["communication_one","communication_two"];
sontdesmedecins = ["medecin_one","medecin_two"];
sontdesingenieurs = ["mecano_one","mecano_two"];
sontdespilotes = ["pilote_one","pilote_two"];
sontdescontractor = ["contractor_1","contractor_2","contractor_3","contractor_4"];

sontdesappuismanageurs = [Demandeur_appui];
sontdesappuisexoertcoms = [Demandeur_appui];
sontdesappuismedicals = [];
sontdesappuisingenieurs = [];
sontdesappuispilotes = [];
sontdesappuiscontractor = [];
```



