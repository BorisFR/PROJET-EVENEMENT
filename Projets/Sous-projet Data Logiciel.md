# Sous-projet D - Data Logiciel

## 1. Objectif

Fournir le socle logiciel commun du championnat: ingestion des evenements, moteur de course, stockage, API et services d'administration.

## 2. Perimetre

- Collecte des evenements capteurs (mode Hybride RFID-UWB).
- Moteur de calcul: tours, temps, meilleur tour, ecarts, drapeaux.
- Gestion des evenements stand: pit-in, pit-out, type d'intervention, duree d'arret.
- Base de donnees et historisation complete.
- API pour telemetry et affichage.
- Gestion des droits (admin, jury, ecran public).

## 3. Livrables

1. Architecture logicielle (diagramme + composants).
2. Schema de donnees versionne.
3. API documentee (contrats d'echange).
4. Outils d'admin (correction manuelle et audit).
5. Export officiel des resultats.
6. Journal stand consolide (interventions et impacts course).

## 4. KPI

- Latence evenement -> classement <= 1 seconde.
- Disponibilite service >= 99% en endurance.
- 100% des corrections manuelles tracees.
- 100% des evenements stand horodates et relies a un vehicule.

## 5. Interfaces

- Entrees: sous-projet Hybride RFID-UWB, Telemetrie.
- Sorties: sous-projet Affichage, export jury, rapport final.

## 6. Organisation en 4 periodes

1. **Periode 1 - Cahier des charges**
	- Specifier modeles de donnees, API et regles de calcul course.
	- Specifier les objets stand et leurs impacts (temps en stand, type d'arret).
2. **Periode 2 - Prototypage**
	- Prototype ingestion + moteur de course + persistance.
	- Prototype endpoints stand.
3. **Periode 3 - Realisation et communication inter-projets**
	- Integration complete avec C, E, F et G.
	- Validation des flux stand de bout en bout.
4. **Periode 4 - Finalisation**
	- Durcissement exploitation, audit, sauvegarde, dossier run.
