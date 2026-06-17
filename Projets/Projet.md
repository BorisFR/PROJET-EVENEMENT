# Projet - Systeme de suivi des vehicules miniatures (Championnat JUNIA)

## 1. Contexte

Dans le cadre du Championnat JUNIA, des vehicules miniatures evoluent sur un circuit lors d'epreuves de qualification et d'endurance.
Le present projet vise a mettre en place un systeme de suivi temps reel pour fiabiliser l'arbitrage, enrichir l'analyse technique et ameliorer l'experience participant/public.

## 2. Objectif general

Concevoir et deployer un systeme capable de suivre chaque vehicule sur le circuit en temps reel, avec des donnees fiables et exploitables:

- detection du depart et de l'arrivee,
- comptage automatique des tours,
- calcul des temps intermediaires,
- localisation sur le circuit,
- telemetrie embarquee (selon maturite des equipes),
- affichage en direct des classements et etats de course.

## 3. Objectifs mesurables (edition pilote)

1. Identifier 100% des vehicules engages de maniere unique.
2. Atteindre une precision de chronometrage inferieure ou egale a 100 ms au passage de ligne.
3. Garantir un taux de disponibilite du systeme superieur ou egal a 99% sur la duree de course.
4. Afficher les classements avec un delai de mise a jour inferieur ou egal a 1 seconde.
5. Conserver un historique complet des donnees de course pour analyse post-evenement.

## 4. Perimetre

### Inclus

- Instrumentation du circuit (zones de detection).
- Identification des vehicules.
- Acquisition et traitement des evenements de passage.
- Calcul des indicateurs de course (tours, temps, positions).
- Tableau de bord jury/organisateurs et affichage public.
- Export des resultats et journal technique.

### Hors perimetre (phase 1)

- Pilotage automatique des vehicules.
- Arbitrage completement autonome sans supervision humaine.
- Ouverture multi-sites simultanes.

## 5. Exigences fonctionnelles

Le systeme doit:

1. Associer chaque vehicule a un identifiant unique avant le depart.
2. Detecter automatiquement les franchissements de zones (ligne de depart/arrivee et splits).
3. Mettre a jour en continu:
	- nombre de tours,
	- temps au tour,
	- meilleur tour,
	- classement en direct,
	- ecarts entre vehicules.
4. Fournir un mode de correction manuelle securise (en cas d'incident capteur).
5. Generer un rapport final: classement, incidents, chronologie des evenements.

## 6. Exigences non fonctionnelles

- Fiabilite: resistance aux pertes ponctuelles de signal.
- Robustesse: fonctionnement stable en environnement bruite (radio, lumiere, vibrations).
- Securite: droits differencies (admin, jury, affichage public).
- Tracabilite: conservation des logs horodates et des corrections manuelles.
- Simplicite d'usage: interface exploitable par une equipe organisatrice etudiante.

## 7. Problemes techniques a resoudre

1. **Identification vehicule**
	- Eviter collisions d'identifiants et erreurs de lecture.
2. **Localisation sur circuit**
	- Trouver le bon compromis entre precision, cout et complexite d'installation.
3. **Synchronisation temporelle**
	- Aligner toutes les mesures sur une reference d'horloge commune.
4. **Gestion des cas limites**
	- depassements rapproches,
	- arrets en piste,
	- retour stand,
	- perte temporaire d'un capteur.

## 8. Architecture retenue (decision actee)

### Hybride RFID-UWB

- RFID assure le comptage officiel et le chronometrage.
- UWB assure la localisation fine et l'analyse de trajectoire.
- Le moteur hybride fusionne les donnees et gere les modes degrades.

Decision actee: l'architecture retenue pour l'edition est **Hybride RFID-UWB**.

## 9. Proposition de demarrage (MVP valide)

Le MVP est valide en approche hybride:

- comptage officiel des tours via portique de passage (RFID ou balise dediee),
- points intermediaires simples sur 2 a 3 sections,
- telemetrie embarquee minimale (tension batterie + temperature moteur) quand disponible,
- tableau de bord web local avec export CSV.

Cette approche permet une premiere edition fiable, puis une evolution vers une localisation plus fine (UWB ou vision) sur editions suivantes.

## 10. Architecture fonctionnelle cible

1. **Couche terrain**: capteurs piste + identifiants vehicules.
2. **Couche acquisition**: collecte des evenements (microcontroleur/edge).
3. **Couche traitement**: moteur de course (regles de comptage et classement).
4. **Couche stockage**: base de donnees d'evenements et de resultats.
5. **Couche restitution**: interfaces jury, ecran public et exports.

## 11. Plan de mise en oeuvre

### Phase 1 - Cadrage (2 a 3 semaines)

- Valider les exigences de precision et de disponibilite.
- Confirmer le plan de deploiement de l'architecture Hybride RFID-UWB.
- Definir le protocole de test.

### Phase 2 - Prototype technique (4 a 6 semaines)

- Instrumenter une portion de circuit.
- Implementer comptage tours + chronometrage.
- Realiser une interface de suivi basique.

### Phase 3 - Integration evenement (4 semaines)

- Etendre au circuit complet.
- Ajouter gestion des incidents et corrections manuelles.
- Faire des repetitions generales avec equipes pilotes.

### Phase 4 - Exploitation et bilan

- Operer le systeme le jour J.
- Produire les resultats officiels.
- Capitaliser les retours pour edition suivante.

## 12. Indicateurs de succes

- Ecart moyen entre comptage automatique et verification manuelle.
- Nombre d'incidents techniques par heure de course.
- Temps de reprise apres incident.
- Satisfaction jury/organisateurs sur la lisibilite des donnees.
- Taux d'equipes ayant telemetrie exploitable.

## 13. Risques et mitigations

| Risque | Impact | Mitigation |
|---|---|---|
| Defaillance capteur principal | Fort | Redondance sur ligne depart/arrivee + procedure manuelle de secours |
| Precision insuffisante | Fort | Campagne de calibration et tests charges avant evenement |
| Saturation systeme en finale | Moyen | Tests de charge + architecture locale resilient |
| Erreurs operateur | Moyen | Formation jury + interface avec controles de coherence |
| Integrations equipes heterogenes | Moyen | Standard de donnees minimal et guide d'integration |

## 14. Livrables attendus

1. Dossier d'architecture technique.
2. Cahier de tests et resultats de validation.
3. Tableau de bord operationnel (jury + affichage public).
4. Procedure exploitation et gestion d'incident.
5. Rapport post-evenement avec recommandations d'amelioration.

## 15. Decisions a prendre maintenant

1. Valider le planning de deploiement de l'architecture Hybride RFID-UWB.
2. Verrouiller le budget final de mise en production.
3. Nommer les responsables d'integration inter-projets.
4. Valider le plan de repetition generale avant course.

Une validation rapide de ces 4 points permet de lancer l'execution du deploiement sans retarder le calendrier global du championnat.

## 16. Strategie portefeuille en 5 sous-projets

Pour fiabiliser la livraison de l'evenement, le projet est restructure en 5 sous-projets coordonnes:

1. Sous-projet C: Hybride RFID-UWB.
2. Sous-projet D: Data Logiciel (moteur de course, base, API, audit).
3. Sous-projet E: Vehicule equipe pilote (vehicule de reference).
4. Sous-projet F: Telemetrie vehicules.
5. Sous-projet G: Affichage informations course.

Le sous-projet C (Hybride RFID-UWB) est l'architecture retenue. Les sous-projets D/E/F/G sont des lots structurants et obligatoires pour l'exploitation jour J.

Le stand maintenance est une fonctionnalite du circuit et de l'exploitation course, pas un sous-projet autonome. Son impact doit etre visible dans le suivi de course (statuts pit-stop, temps en stand, nombre d'interventions) et mesure dans la telemetrie.

### 16.0 Legende commune des schemas

- C: Hybride RFID-UWB (architecture capteurs piste).
- D: Data Logiciel (moteur de course, base, API, audit).
- E: Vehicule equipe pilote (vehicule de reference d'integration).
- F: Telemetrie vehicules (collecte et qualite des mesures).
- G: Affichage course (jury, operateur, public).
- ST: Contrainte transverse fonction stand circuit.

### 16.1 Vue structurelle - dependances des sous-projets (Mermaid)

```mermaid
flowchart LR
	C[C - Hybride RFID-UWB\nArchitecture capteurs piste]
	D[D - Data Logiciel\nMoteur course, base, API, audit]
	E[E - Vehicule equipe pilote\nVehicule de reference integration]
	F[F - Telemetrie vehicules\nCollecte et qualite mesures]
	G[G - Affichage course\nJury, operateur, public]

	ST[Contrainte transverse\nFonction stand circuit]

	C --> D
	E --> F
	C --> F
	D --> G
	F --> G

	E --> ST
	ST --> D
	ST --> F
	ST --> G

	C -.decision technologique actee.-> PROJ[Projet championnat JUNIA]
	D --> PROJ
	E --> PROJ
	F --> PROJ
	G --> PROJ
```

### 16.2 Vue temporelle - progression par periodes (Mermaid)

```mermaid
flowchart LR
	subgraph P1[Periode 1 - Cahier des charges]
		C1[C - Regles fusion RFID/UWB\nChoix modules]
		D1[D - Modeles donnees\nAPI cibles]
		E1[E - Interfaces vehicule\nContraintes stand]
		F1[F - Plan telemetrie\nCapteurs minimum]
		G1[G - Maquettes affichage\nKPI visibles]
	end

	subgraph P2[Periode 2 - Prototypage]
		C2[C - Prototype hybride\nPortique + 3 ancres]
		D2[D - Moteur course v0\nFusion basique]
		E2[E - Vehicule instrumente\nESP32-S3 + DW3000]
		F2[F - Acquisition telemetrie\nFlux temps reel]
		G2[G - Ecran live v0\nClassement + pit-stop]
	end

	subgraph P3[Periode 3 - Integration]
		C3[C - Validation modes degrades]
		D3[D - Integration complete\nAudit incidents]
		E3[E - Endurance vehicule\nProcedure stand]
		F3[F - Correlation capteurs\nQualite donnees]
		G3[G - Affichage operationnel\nJury/public]
	end

	subgraph P4[Periode 4 - Finalisation]
		C4[C - Dossier decision\nArchitecture stable]
		D4[D - Exploitation jour J\nResultats officiels]
		E4[E - Checklist maintenance\nKit rechange]
		F4[F - Seuils telemetrie\nAlertes robustes]
		G4[G - Restitution finale\nExports et bilan]
	end

	C1 --> C2 --> C3 --> C4
	D1 --> D2 --> D3 --> D4
	E1 --> E2 --> E3 --> E4
	F1 --> F2 --> F3 --> F4
	G1 --> G2 --> G3 --> G4

	C2 --> D2
	E2 --> F2
	D3 --> G3
	F3 --> G3

	ST[Contrainte transverse stand] --> D2
	ST --> F2
	ST --> G2
	ST --> D3
	ST --> F3
	ST --> G3
```

## 17. Decision technologique validee

La decision technologique est validee: **Hybride RFID-UWB retenu**.

## 18. Jalons de deploiement

1. Jalon J1 (fin cadrage): protocole de test valide.
2. Jalon J2 (fin prototypes): resultats preliminaires et corrections.
3. Jalon J3 (fin integration): repetition generale en condition quasi-reelle.
4. Jalon J4 (go-live): validation finale de l'architecture hybride pour l'evenement.

## 19. Planning operationnel

Le planning detaille d'execution en 4 periodes est documente dans:

- [Planning operationnel 4 periodes.md](Planning%20operationnel%204%20periodes.md)

Ce planning couvre la conduite des sous-projets de deploiement de l'architecture hybride et des lots transverses (data, vehicule, telemetrie, affichage), avec integration obligatoire de la fonction stand dans le suivi et la telemetrie.

## 20. Documentation portefeuille

Les fiches detaillees des sous-projets sont documentees dans:

- [Sous-projet Hybride RFID-UWB.md](Sous-projet%20Hybride%20RFID-UWB.md)
- [Sous-projet Data Logiciel.md](Sous-projet%20Data%20Logiciel.md)
- [Sous-projet Vehicule equipe pilote.md](Sous-projet%20Vehicule%20equipe%20pilote.md)
- [Sous-projet Telemetrie vehicules.md](Sous-projet%20Telemetrie%20vehicules.md)
- [Sous-projet Affichage course.md](Sous-projet%20Affichage%20course.md)
- [Portefeuille sous-projets Championnat.md](Portefeuille%20sous-projets%20Championnat.md)

Contrainte transverse:

- [Contrainte transverse - Fonction stand circuit.md](Contrainte%20transverse%20-%20Fonction%20stand%20circuit.md)
