# Sous-projet E - Vehicule equipe pilote

## 1. Objectif

Concevoir un vehicule equipe pilote servant de reference d integration et de validation pour les capteurs, la telemetrie et les operations de stand.

## 2. Perimetre

- Chassis, motorisation, alimentation batterie.
- Integration support capteurs pour mode Hybride RFID-UWB et capteurs telemetrie.
- Harnais cablage standard et points de maintenance rapide.
- Compatibilite operations stand (acces batterie, reparation express, remise en piste).
- Check-list pre-course et post-course.

## 3. Architecture electronique embarquee

### 3.0 Schema architecture vehicule (Mermaid)

```mermaid
flowchart LR
	BATT[Batterie LiPo + BMS] --> REG[Regulateur 3.3V / 5V]
	REG --> MCU[ESP32-S3]
	MCU <-->|SPI| UWB[DW3000 UWB Tag]
	MCU <-->|I2C| IMU[IMU optionnelle]
	RFID[Tag RFID passif UHF] -.lu au passage.-> PORTIQUE[Portique RFID]
	MCU -->|WiFi MQTT| SRV[Serveur Data Logiciel]
	UWB <-- TWR --> ANCRES[Ancres UWB circuit]
```

### 3.1 Composants embarques

| Composant | Reference | Role |
|---|---|---|
| Microcontroleur | ESP32-S3 | Cerveau : orchestre UWB, publie MQTT via WiFi |
| Tag RFID | UHF passif Gen2 autocollant | Detection au passage du portique (sans alimentation) |
| Chipset UWB | Qorvo DW3000 via SPI | Tag UWB - reponse TWR aux ancres du circuit |
| IMU (optionnel) | MPU6050 ou ICM42688 via I2C | Donnees telemetrie - sous-projet F |
| Batterie | LiPo 1S ou 2S + BMS | Alimentation embarquee |
| Regulateur | 3,3V et 5V | Alimentation ESP32-S3 et peripheriques |

### 3.2 Flux de donnees vehicule

- ESP32-S3 interroge le DW3000 (SPI) -> calcul TWR avec les ancres UWB.
- ESP32-S3 publie position + horodatage en MQTT via WiFi vers le serveur.
- Tag RFID passif detecte independamment par le lecteur du portique au passage.
- IMU (si present) transmis au sous-projet F - Telemetrie.

### 3.2.1 Sequence simplifiee (Mermaid)

```mermaid
sequenceDiagram
	participant V as Vehicule ESP32-S3
	participant A as Ancres UWB
	participant P as Portique RFID
	participant S as Serveur Fusion

	V->>A: Mesures TWR (DW3000)
	A-->>V: Distances / qualite
	V->>S: MQTT position + timestamp
	V->>P: Passage ligne D/A (tag RFID)
	P->>S: Evenement tour RFID
	S->>S: Fusion RFID/UWB et validation tour
```

### 3.3 Points de fixation physique

- Tag RFID : fixe sur face superieure ou laterale visible depuis le portique.
- Module UWB DW3000 : fixe en hauteur pour meilleure portee ligne de vue.
- Antenne UWB : degagee de la carrosserie metallique pour eviter les reflexions.

## 4. Livrables

1. Dossier conception mecanique/electrique.
2. Nomenclature materielle (BOM vehicule).
3. Procedure d integration capteurs.
4. Rapport tests roulage + endurance.
5. Kit de pieces de rechange recommande.
6. Procedure pit-stop vehicule (batterie + controle securite).

## 5. KPI

- Disponibilite vehicule >= 95% sur sessions d essai.
- Temps moyen de remplacement batterie <= 2 minutes.
- 100% des interfaces capteurs fonctionnelles avant essais officiels.

## 6. Interfaces

- Entrees: exigences du sous-projet Hybride RFID-UWB et Telemetrie.
- Sorties: vehicule de test pour scenarios qualification/endurance.

## 7. Organisation en 4 periodes

1. **Periode 1 - Cahier des charges**
- Exigences vehicule, interfaces capteurs, contraintes stand.
- BOM initiale : ESP32-S3, DW3000, tag RFID, IMU, batterie.
2. **Periode 2 - Prototypage**
- Prototype roulant instrumente (ESP32-S3 + DW3000 + tag RFID).
- Validation communication MQTT et ranging UWB.
3. **Periode 3 - Realisation et communication inter-projets**
- Integration avec tracking, telemetrie et suivi des pit-stop.
- Tests endurance capteurs sur circuit.
4. **Periode 4 - Finalisation**
- Fiabilisation endurance, documentation maintenance, checklist jour J.
