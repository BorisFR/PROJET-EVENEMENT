# Sous-projet C - Hybride RFID-UWB

## 1. Objectif

Deployer l architecture hybride retenue, ou RFID fournit le comptage officiel et UWB enrichit la localisation, afin de combiner fiabilite operationnelle et richesse de donnees.

## 2. Hypothese

Le mode hybride peut offrir le meilleur compromis pour l edition pilote:

- RFID pour les evenements critiques de classement,
- UWB pour la position et l analyse avancee,
- degradation maitrisee en cas de panne partielle d un sous-systeme.

## 3. Perimetre technique

- Portique RFID depart/arrivee (source officielle de tours).
- Infrastructure UWB pour tracking en continu.
- Moteur de fusion des donnees (regles de priorite).
- Gestion d etats degradees (RFID seul ou UWB seul temporaire).
- Dashboard avec niveau de confiance par donnee.

### 3.1 Schema d architecture globale (Mermaid)

```mermaid
flowchart LR
	subgraph Circuit
		V1[Vehicule 1\nESP32-S3 + DW3000 + Tag RFID]
		V2[Vehicule N\nESP32-S3 + DW3000 + Tag RFID]
		A0[Ancre UWB #0\nAu portique]
		A1[Ancre UWB #1]
		A2[Ancre UWB #2]
		A3[Ancre UWB #3]
		P[Portique RFID\nAntenne + Lecteur UHF]
	end

	V1 <-- TWR --> A0
	V1 <-- TWR --> A1
	V1 <-- TWR --> A2
	V2 <-- TWR --> A3
	V1 -->|Passage tour| P
	V2 -->|Passage tour| P

	P --> GW[Gateway ESP32-S3 Portique]
	A0 --> GW
	A1 --> AP[AP WiFi dedie]
	A2 --> AP
	A3 --> AP
	GW --> AP
	AP --> MQ[Broker MQTT Mosquitto]
	MQ --> FUS[Serveur Data Logiciel\nMoteur de fusion RFID/UWB]
	FUS --> DASH[Dashboard Operations + Audit]
```

## 4. Materiel et composants cibles

### 4.1 Plateforme microcontroleur

- **ESP32-S3** retenu comme cerveau central de chaque noeud (vehicule, portique, ancre).
- Avantages : WiFi natif, SPI, UART, USB, puissance de calcul suffisante pour la logique de fusion locale.
- Limite : pas de RF UWB ni RFID UHF integre - necessite modules compagnons.

### 4.2 Composants UWB

| Composant | Reference | Precision / Prix |
|---|---|---|
| Chipset UWB | Qorvo DW3000 (successeur DW1000) | ~10-30 cm |
| Module integre | ESP32-S3 + DW3000 (ex. Makerfabs UWB Pro) | ~25-40 EUR/unite |
| Kit dev complet | Qorvo MDEK1001 (12 noeuds) | ~500 EUR |

- Protocole retenu : **Two-Way Ranging (TWR)** - evite la synchronisation cableee des ancres (vs TDOA).
- Frequence : canal 5 (6,5 GHz) ou canal 9 (8 GHz).
- Librairie : Qorvo decadriver + portages Arduino/ESP-IDF disponibles sur GitHub.

### 4.3 Composants RFID

| Composant | Reference | Portee / Prix |
|---|---|---|
| Lecteur UHF UART | SparkFun M6E-Nano (ThingMagic) | 5-8 m, ~100 EUR |
| Lecteur industriel | Impinj R420 / Zebra FX7500 | 10+ m, 800-1500 EUR |
| Antenne | Patch directionnel 9 dBi 860-960 MHz | 30-80 EUR |
| Tags vehicule | Tags UHF passifs Gen2 autocollants | <1 EUR/unite |

- Pour edition etudiante : M6E-Nano + antenne patch = bon compromis budget/performance.

### 4.4 Infrastructure reseau

- Broker MQTT : **Mosquitto** sur le serveur Data Logiciel.
- Format de message : JSON (lisibilite) ou Protobuf (performance).
- Transport : WiFi 2,4 GHz, topologie en etoile sur AP dedie au circuit.

### 4.5 Ancres UWB sur le circuit

Minimum **3-4 ancres** pour une localisation 2D fiable :

| Ancre | Position recommandee | Role |
|---|---|---|
| #0 | Portique depart/arrivee | Reference absolue + synchronisation |
| #1 | Dernier virage avant D/A | Couverture arc principal |
| #2 | Milieu de circuit | Couverture centrale |
| #3 | Virage oppose | Couverture complete |

Chaque ancre = ESP32-S3 + DW3000 + alimentation batterie 18650 (ou filaire si disponible).

### 4.6 Contenu d un vehicule

| Composant | Role |
|---|---|
| Tag RFID passif UHF Gen2 | Detection au passage du portique (sans alimentation propre) |
| Module DW3000 (UWB tag) | Reponse TWR aux ancres, localisation en continu |
| ESP32-S3 | Orchestre UWB, publie position en MQTT via WiFi |
| IMU MPU6050 / ICM42688 | Optionnel - donnees telemetrie (sous-projet F) |
| Batterie LiPo + BMS | Alimentation embarquee |

### 4.7 Contenu d un portique depart/arrivee

| Composant | Role |
|---|---|
| Antenne RFID patch 9 dBi | Detection tags UHF des vehicules au passage |
| Lecteur RFID UHF (M6E-Nano) | Lecture tags, interface UART vers ESP32-S3 |
| ESP32-S3 Gateway | Interface lecteur RFID + ancre UWB #0 + publication MQTT |
| Module DW3000 (ancre #0) | Ancre UWB de reference, position connue |
| Alimentation filaire | Secteur ou 12V stabilise (pas de batterie sur infra fixe) |

### 4.7.1 Schema portique (Mermaid)

```mermaid
flowchart TB
	A[Tag RFID vehicule] --> B[Antenne RFID patch 9 dBi]
	B --> C[Lecteur RFID UHF]
	C -->|UART| D[ESP32-S3 Gateway]
	E[Module UWB DW3000\nAncre #0] -->|SPI| D
	D -->|WiFi MQTT| F[Serveur Data Logiciel]
	G[Alimentation 12V / Secteur] --> C
	G --> D
```

### 4.8 Service de fusion de flux evenementiels

- **Regle de fusion** : si RFID confirme un tour dans +-100 ms de la position UWB au portique -> tour officiel valide ; sinon -> alerte discordance.
- RFID = source officielle de classement (priorite absolue).
- UWB = enrichissement de position et gestion mode degrade si RFID indisponible.
- Base de donnees horodatee unique geree par le sous-projet D - Data Logiciel.
- Interface d operations et d audit avec niveau de confiance par donnee.

### 4.8.1 Schema logique de fusion (Mermaid)

```mermaid
flowchart TD
	R[Evenement RFID tour] --> C{Ecart temps\n<= 100 ms ?}
	U[Position UWB proche portique] --> C
	C -->|Oui| V[Tour officiel valide]
	C -->|Non| A[Alerte discordance\ncontrole operationnel]
	V --> DB[Base horodatee unique]
	A --> DB
	DB --> UI[Dashboard confiance + audit]
```

## 5. Protocole de test

### Scenario 1 - Mode nominal

- 6 a 12 vehicules.
- Verification coherence RFID vs UWB.
- Mesure qualite de fusion des donnees.

### Scenario 2 - Endurance

- 60 a 120 minutes.
- Stabilite du systeme global.
- Controle de la charge de traitement et de la latence.

### Scenario 3 - Panne partielle

- Coupure RFID simulee (courte duree).
- Coupure UWB simulee (courte duree).
- Validation des modes de secours et reprise.

## 6. KPI et seuils

1. Precision officielle (RFID) <= 100 ms.
2. Disponibilite globale >= 99%.
3. Taux d evenements classes automatiquement >= 99%.
4. Taux de position valide (UWB) >= 98%.
5. Temps de bascule en mode degrade <= 10 secondes.

## 7. Risques principaux

- Complexite d integration et de synchronisation des 2 systemes.
- Besoin de competences techniques plus larges (DW3000, RFID UHF, MQTT, fusion evenementielle).
- Couts combines potentiellement eleves (prevoir ~300-500 EUR pour edition etudiante).
- Couverture WiFi insuffisante sur circuit : prevoir AP dedie et test de couverture en periode 2.
- Synchronisation temporelle des ancres UWB : TWR retenu pour eviter ce probleme (vs TDOA).

## 8. Livrables

1. Architecture de reference hybride (schemas cablage vehicule, portique, ancres).
2. BOM complete : vehicule pilote, portique, ancres UWB.
3. Regles de fusion et priorite de sources.
4. Procedures mode degrade et reprise.
5. Journal de tests, incidents et performance.
6. Score final sur matrice de decision.

## 9. Cible validee

L hybride RFID-UWB est retenu comme architecture cible pour l edition 1.

Le sous-projet doit livrer:

- la fiabilite de classement,
- la valeur des donnees de localisation,
- la capacite d exploitation par l organisation.

## 10. Organisation en 4 periodes

1. **Periode 1 - Cahier des charges**
- Regles de fusion et priorites de sources (RFID/UWB).
- Definition des cas stand a prendre en compte.
- Choix definitif du module DW3000 et du lecteur RFID UHF.
- Definition du BOM vehicule pilote et BOM portique.
2. **Periode 2 - Prototypage**
- Prototype fusion v0 en mode nominal (1 vehicule, portique + 3 ancres).
- Validation TWR sur circuit ou espace exterieur equivalent.
- Test de couverture WiFi et stabilite MQTT.
- Validation des premiers cas de mode degrade.
3. **Periode 3 - Realisation et communication inter-projets**
- Integration avec Data Logiciel, Telemetrie et Affichage.
- Validation des transitions stand et reprise en piste.
- Tests avec 6 a 12 vehicules simultanement.
4. **Periode 4 - Finalisation**
- Stabilisation mode degrade, robustesse, dossier de decision.
- Documentation complete : BOM, schemas de cablage, procedures installation portique et ancres.
