# Portefeuille des sous-projets - Championnat JUNIA

## 1. Vision portefeuille

Le projet global est restructure en 5 sous-projets coordonnes afin de livrer un systeme de course complet, testable et exploitable le jour J.

## 2. Liste des sous-projets

1. C - Hybride RFID-UWB: architecture retenue pour l'evenement.
2. D - Data Logiciel: moteur de course, base, API, audit.
3. E - Vehicule equipe pilote: vehicule reference d'integration.
4. F - Telemetrie vehicules: collecte donnees techniques embarquees.
5. G - Affichage informations course: ecrans public, jury, stand.

Capacite transverse obligatoire:

- Fonction stand sur circuit (maintenance, changement batterie, reparation rapide) integree au suivi de course et mesuree dans la telemetrie.

## 3. Dependances majeures

- D (Data Logiciel) depend du flux C (Hybride) et de F.
- G (Affichage) depend de D et F.
- F (Telemetrie) depend de E (vehicule pilote).
- La fonction stand depend de E et alimente D/F/G (journal interventions, etats stand, temps en pit).

## 4. Gouvernance proposee

- 1 responsable par sous-projet.
- 1 PMO projet global pour arbitrage inter-lots.
- Comite integration hebdomadaire (D, F, G obligatoires).
- Revue de risque bimensuelle avec decision go/no-go sur lots critiques.

## 5. Jalons portfolio

1. J1: architecture et interfaces valides pour 5 sous-projets.
2. J2: premieres integrations techniques (C + D + E).
3. J3: simulation course avec fonction stand, telemetrie et affichage.
4. J4: repetition generale et validation operationnelle complete.

## 6. Criteres de succes portfolio

- 100% des sous-projets ont un responsable et un livrable principal valide.
- Tous les flux critiques inter-lots sont testes au moins 1 fois en condition quasi-reelle.
- Decision technologique finale formalisee et signee: Hybride RFID-UWB.
- Fonction stand operationnelle, visible dans le suivi de course et mesuree en telemetrie.
