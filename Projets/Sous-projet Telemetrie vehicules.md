# Sous-projet F - Telemetrie vehicules

## 1. Objectif

Collecter, transmettre et exploiter les donnees techniques embarquees des vehicules pour le suivi course, la maintenance preventive et l'analyse post-course.

## 2. Perimetre

- Capteurs minimum: tension batterie, courant, temperature moteur/controleur.
- Frequence d'echantillonnage et protocole de transmission.
- Passerelle d'ingestion vers Data Logiciel.
- Alertes seuils critiques (surchauffe, sous-tension).
- Mesure d'impact stand: etat batterie avant/apres, temperatures avant/apres, evenement changement batterie.

## 3. Livrables

1. Standard telemetrie v1 (noms de champs, unites, cadence).
2. Bibliotheque d'integration vehicule.
3. Pipeline de collecte temps reel.
4. Tableau d'alertes techniques.
5. Rapport post-course d'etat de sante vehicule.
6. Tableau des indicateurs stand (duree, recuperation, incidents).

## 4. KPI

- Taux de messages telemetrie recus >= 98%.
- Latence telemetrie -> affichage <= 2 secondes.
- Detection alertes critiques <= 5 secondes.
- 100% des arrets stand traces avec avant/apres intervention.

## 5. Interfaces

- Entrees: sous-projet Vehicule equipe pilote.
- Sorties: sous-projet Data Logiciel et Affichage.

## 6. Organisation en 4 periodes

1. **Periode 1 - Cahier des charges**
	- Definir format des messages, cadence, seuils d'alerte.
	- Definir les mesures obligatoires liees au stand.
2. **Periode 2 - Prototypage**
	- Prototyper acquisition capteurs et transmission temps reel.
3. **Periode 3 - Realisation et communication inter-projets**
	- Integrer avec Data Logiciel et Affichage.
	- Valider mesures avant/apres pit-stop.
4. **Periode 4 - Finalisation**
	- Stabiliser pipeline, alertes, rapport final et procedure exploitation.
