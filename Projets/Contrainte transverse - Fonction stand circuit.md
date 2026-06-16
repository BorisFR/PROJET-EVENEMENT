# Contrainte transverse - Fonction stand circuit

## 1. Statut

La fonction stand est une capacite du circuit et de l'exploitation course.
Ce n'est pas un sous-projet autonome.

## 2. Fonction attendue

Le stand permet en course:

- reparation rapide,
- changement batterie,
- controle securite,
- remise en piste.

### 2.1 Schema topologie stand/circuit (Mermaid)

```mermaid
flowchart LR
	subgraph CIRCUIT[Zone circuit]
		LIGNE[Ligne depart/arrivee\nPortique RFID]
		PISTE[Piste active\nTracking UWB]
		ENTREE[Voie pit-in]
		SORTIE[Voie pit-out]
	end

	subgraph STAND[Zone stand]
		BOX[Box stand\nIntervention vehicule]
		BATT[Poste batterie]
		CTRL[Poste controle securite]
		REP[Poste reparation rapide]
	end

	subgraph DATA[Systeme information]
		D[D - Data Logiciel\nJournal stand + classement]
		F[F - Telemetrie\nAvant/Apres intervention]
		G[G - Affichage course\nOperateur / public]
	end

	PISTE --> ENTREE
	ENTREE --> BOX
	BOX --> BATT
	BOX --> CTRL
	BOX --> REP
	BOX --> SORTIE
	SORTIE --> PISTE

	ENTREE -->|Evenement pit-in| D
	SORTIE -->|Evenement pit-out| D
	BOX -->|Duree arret + type intervention| D
	BATT -->|Etat batterie avant/apres| F
	CTRL -->|Alertes securite| F
	REP -->|Type reparation| D

	D --> G
	F --> G
	LIGNE -->|Impact classement| D
```

### 2.2 Timeline evenementielle pit-stop (Mermaid)

```mermaid
sequenceDiagram
	participant V as Vehicule
	participant P as Portique / Detection piste
	participant D as Data Logiciel
	participant F as Telemetrie
	participant G as Affichage

	V->>P: Entree voie stand (pit-in)
	P->>D: Evenement pit-in horodate
	D->>G: Afficher vehicule en stand + chrono pit-stop

	V->>F: Mesures avant intervention
	Note over V,F: Batterie, temperature, alertes

	V->>D: Type intervention (batterie/reparation/controle)
	D->>G: Mise a jour intervention en cours

	V->>P: Sortie stand (pit-out)
	P->>D: Evenement pit-out horodate
	D->>D: Calcul duree d'arret + impact classement
	D->>G: Afficher reprise piste + ecart genere
	F->>D: Mesures apres intervention
```

## 3. Exigences de suivi course

Le suivi de course doit integrer au minimum:

1. evenement pit-in (entree stand) par vehicule,
2. evenement pit-out (sortie stand) par vehicule,
3. duree d'arret en stand,
4. type d'intervention (batterie, reparation, controle),
5. impact au classement (ecart genere).

## 4. Exigences telemetrie

La telemetrie doit mesurer au minimum:

1. etat batterie avant/apres stand,
2. temperature moteur/controleur avant/apres stand,
3. horodatage changement batterie,
4. alertes critiques associees a l'arret stand.

## 5. Exigences affichage

L'affichage course doit montrer:

1. vehicule actuellement en stand,
2. compteur temps pit-stop en direct,
3. derniere intervention effectuee,
4. reprise en piste et impact sur l'ecart.

## 6. Lots responsables

- Sous-projet E Vehicule equipe pilote: compatibilite maintenance rapide.
- Sous-projet D Data Logiciel: modeles de donnees et journal stand.
- Sous-projet F Telemetrie vehicules: mesures avant/apres intervention.
- Sous-projet G Affichage informations course: rendu operateur/public des evenements stand.
