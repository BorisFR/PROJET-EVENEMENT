# Sous-projet G - Affichage informations course

## 1. Objectif

Construire les interfaces d'affichage temps reel pour le jury, les equipes et le public: classement, ecarts, statut course, incidents, telemetrie synthese.

## 2. Perimetre

- Ecran public principal (classement live, ecarts, tours).
- Vue jury/commissaires (incidents, corrections, drapeaux).
- Vue equipe stand (etat vehicule, alertes telemetrie).
- Bandeau "ce qui se passe en course" (events majeurs).
- Affichage stand en direct (vehicule en stand, duree pit-stop, type d'intervention).

## 3. Livrables

1. Maquettes fonctionnelles des 3 vues.
2. Application d'affichage connectee aux API Data Logiciel.
3. Mode degrade en cas de perte de flux.
4. Journal d'evenements visibles pendant course.
5. Guide operateur affichage jour J.
6. Vue stand dediee (operations maintenance en course).

## 4. KPI

- Rafraichissement donnees <= 1 seconde (classement).
- Disponibilite affichage >= 99% pendant course.
- Temps de reprise mode degrade <= 30 secondes.

## 5. Interfaces

- Entrees: sous-projet Data Logiciel + Telemetrie.
- Sorties: affichage public, jury, equipe stand en course.

## 6. Organisation en 4 periodes

1. **Periode 1 - Cahier des charges**
	- Definir contenus des vues public, jury et equipe stand.
2. **Periode 2 - Prototypage**
	- Prototype ecrans live (classement, ecarts, evenements).
3. **Periode 3 - Realisation et communication inter-projets**
	- Integration avec Data Logiciel et Telemetrie.
	- Validation affichage des evenements stand (pit-in/pit-out/intervention).
4. **Periode 4 - Finalisation**
	- Stabilisation mode degrade, ergonomie et guide operateur.
