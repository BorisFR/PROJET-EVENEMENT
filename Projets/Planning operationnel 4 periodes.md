# Planning operationnel - Organisation commune en 4 periodes

## 1. Principe d'organisation

Toutes les equipes suivent le meme timing en 4 periodes:

1. Periode 1 - Cahier des charges.
2. Periode 2 - Prototypage.
3. Periode 3 - Realisation et communication inter-projets.
4. Periode 4 - Finalisation.

Cette structure est appliquee a tous les sous-projets:

- C Hybride RFID-UWB
- D Data Logiciel
- E Vehicule equipe pilote
- F Telemetrie vehicules
- G Affichage informations course

Decision actee:

- Architecture retenue pour l'evenement: Hybride RFID-UWB (sous-projet C).

La fonction stand n'est pas un sous-projet. Elle fait partie du circuit et doit etre integree dans les lots D/F/G (suivi, mesures et affichage), ainsi que dans E pour les operations vehicule.

## 2. Objectifs de sortie par periode

| Periode | Objectif commun | Livrable commun |
|---|---|---|
| P1 Cahier des charges | Aligner besoins, contraintes et interfaces | Spec fonctionnelle + exigences + criteres de test |
| P2 Prototypage | Prouver la faisabilite technique de chaque lot | Prototype testable + rapport de mesures |
| P3 Realisation + communication inter-projets | Integrer les sous-systemes et stabiliser les echanges | Version integree v1 + contrats d'interface valides |
| P4 Finalisation | Fiabiliser, documenter et preparer l'exploitation | Version finale + procedure jour J + dossier de decision |

## 3. Detail des activites par sous-projet et par periode

## C - Hybride RFID-UWB

- P1: cahier des charges fusion (priorites de sources, modes degradees).
- P2: prototype moteur de fusion v0.
- P3: integration complete avec D/F/G et gestion des cas stand.
- P4: finalisation des regles de fusion et dossier de deploiement Hybride.

## D - Data Logiciel

- P1: cahier des charges software, schema de donnees, API, droits.
- P2: prototype ingestion, moteur course, stockage, export.
- P3: integration inter-projets (C/F/G) et prise en compte du stand:
  - statut pit-in / pit-out,
  - temps passe au stand,
  - journal d'intervention.
- P4: finalisation operations, audit, sauvegarde, procedure run.

## E - Vehicule equipe pilote

- P1: cahier des charges vehicule et interfaces capteurs.
- P2: prototype vehicule instrumente.
- P3: integration avec tracking + telemetrie + scenario pit-stop reel.
- P4: finalisation fiabilite, maintenance rapide et check-lists.

## F - Telemetrie vehicules

- P1: cahier des charges telemetrie (messages, cadence, seuils alertes).
- P2: prototype collecte capteurs embarques.
- P3: integration avec Data Logiciel et mesures stand:
  - etat batterie avant/apres stand,
  - temperature avant/apres intervention,
  - evenement changement batterie.
- P4: finalisation pipeline, alertes et rapport post-course.

## G - Affichage informations course

- P1: cahier des charges des vues public/jury/equipe.
- P2: prototype ecrans live (classement, ecarts, evenements).
- P3: integration inter-projets et affichage de la fonction stand:
  - vehicule en stand,
  - temps de pit-stop,
  - type d'intervention (batterie/reparation).
- P4: finalisation UX, mode degrade et guide operateur.

## 4. Jalons globaux communs

1. J1 (fin P1): cahiers des charges signes + interfaces validees.
2. J2 (fin P2): prototypes de tous les sous-projets verifies.
3. J3 (fin P3): integration inter-projets reussie en condition quasi-reelle.
4. J4 (fin P4): version finale complete et validation go-live de l'architecture hybride.

## 5. Criteres de validation transverses

- Tous les sous-projets ont boucle les 4 periodes.
- Les flux inter-projets sont testes sans rupture.
- La fonction stand est visible dans le suivi de course et mesuree en telemetrie.
- L'affichage presente classement, ecarts, incidents et informations stand.
