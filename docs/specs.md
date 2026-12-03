# DAQ-6L : Carte d'acquisition de précision 2 voies, 24 bits

**Version :** 1.1 (périmètre réduit de 4 à 2 voies)
**Phase :** 0 (cadrage)
**Outils :** Altium Designer (conception/routage), LTspice (simulation)

## 1. Objectif

Carte d'acquisition de précision 2 voies différentielles, alimentée par USB-C,
conçue pour démontrer de bonnes performances analogiques à côté d'une
alimentation à découpage et d'un microcontrôleur rapide.

Question centrale : comment faire cohabiter bruit numérique et précision
analogique sur une seule carte ?

## 2. Exigences

| ID | Exigence | Cible | Comment vérifier |
|---|---|---|---|
| **Fonctionnel** | | | |
| F1 | Nombre de voies | 2 voies différentielles, échantillonnage simultané | Datasheet ADC, test avec 2 signaux |
| F2 | Résolution | 24 bits | Choix de l'ADC |
| F3 | Fréquence d'échantillonnage | 1 à 32 kSPS, réglable | Test du firmware |
| F4 | Plage d'entrée | ±1,2 V (à confirmer selon l'ADC choisi) | Signal continu appliqué |
| F5 | Liaison avec le PC | USB Full-Speed, envoi continu des données | Script Python de réception |
| **Performance analogique** | | | |
| A1 | Bruit de fond, entrées court-circuitées | < 2 µVrms, 0,1 Hz à 1 kHz | Histogramme + FFT |
| A2 | SNR / ENOB | > 100 dB / > 16 bits effectifs | Sinus 1 kHz, générateur propre |
| A3 | Pas de raie visible due au découpage | Pic à la fréquence du buck < bruit de fond + 6 dB | FFT à la fréquence du buck |
| A4 | Diaphonie entre voies | < -100 dB (à confirmer) | Signal sur voie 1, voie 2 court-circuitée |
| **Alimentation** | | | |
| P1 | Entrée | USB-C, 5 V | Mesure |
| P2 | Consommation | < 0,8 W | Mesure du courant |
| P3 | Rendement du buck | > 85 % à charge nominale | LTspice, puis mesure |
| P4 | Rails | 3,3 V numérique ; 3,3 V ou 5 V analogique (LDO) | Bring-up |
| P5 | Bruit du rail analogique | < 10 µVrms (sortie LDO) | Simulation |
| **CEM** | | | |
| E1 | Émissions conduites | Pré-conformité CISPR 32 classe B, 150 kHz à 30 MHz | RSIL, ou estimation LTspice |
| E2 | Émissions rayonnées | Scan champ proche, pas de point chaud hors zone buck | Sonde de champ proche |
| **Mécanique / PCB** | | | |
| M1 | Taille de la carte | 50 × 40 mm max (à confirmer au placement) | Altium |
| M2 | Nombre de couches | 6 couches, impédance contrôlée | Stackup |
| M3 | Paire différentielle USB | 90 Ω ±10 % | Impedance Calculator |
| M4 | Environnement | Usage en labo, 0 à 50 °C | Aucune vérification |
| **Projet** | | | |
| X1 | Coût visé | < 50 € (composants + 1 carte assemblée) | BOM |

## 3. Architecture prévue

- Entrée USB-C 5 V avec protections (TVS, fusible réarmable, anti-inversion)
- Buck synchrone, puis LDO ultra faible bruit (type LT3042) pour l'analogique
- ADC delta-sigma 24 bits 2 voies (ADS131M02 envisagé) + référence de précision
- MCU STM32 (G4 ou H7), SPI vers l'ADC, USB Full-Speed vers le PC

## 4. Empilement 6 couches (provisoire)

| Couche | Rôle |
|---|---|
| L1 | Signaux + composants |
| L2 | Plan de masse continu |
| L3 | Signaux internes / alim analogique |
| L4 | Alimentations numériques |
| L5 | Plan de masse |
| L6 | Signaux + composants |

## 5. Hors périmètre

USB High-Speed, mémoire externe, isolation galvanique, certification officielle.
Extensions possibles, mais elles alourdiraient le projet.

## 6. Décisions clés

- **Le bruit d'abord :** chaque choix de routage est jugé par son effet sur A1 et A3.
- **Simuler avant de dessiner :** les valeurs du buck et du LDO viennent de LTspice.
- **Réduction de 4 à 2 voies** pour sécuriser la faisabilité (le cœur du projet,
  bruit/CEM/routage, est inchangé).

## 7. Valeurs provisoires (à confirmer en phase 1)

F4, A1, A2 et A4 dépendent de l'ADC retenu. Les comparer à la datasheet et ajuster.

## 8. Capteur de démonstration (à choisir)

Non imposé : la validation (A1, A2) se fait avec entrées court-circuitées
et un générateur. Options : accéléromètre 2 axes, pont de jauges + capteur
de température, ou signal de test seul.

## 9. Structure du dépôt

```
daq-6layer/
├── README.md
├── docs/
│   ├── specs.md
│   ├── component-choices.md
│   └── lessons-learned.md
├── simulation/        # .asc LTspice
├── hardware/          # projet Altium
├── firmware/
├── measurements/
└── images/            # captures pour le post LinkedIn
```
