# Mesure de force avec un capteur Grove et Arduino

> PTUT – Systèmes embarqués – BUT1 Mesures Physiques, IUT de Bordeaux – février 2025

Réalisation d’un appareil de mesure de force à partir d’un capteur résistif **Grove 101020553** (*Force Sensing Resistor*, environ 0,2 à 20 N) et d’une carte **Arduino Uno** : affichage sur écran OLED, seuil d’alarme réglable, enregistrement d’une valeur et suivi sur le moniteur série.

> [!NOTE]
> Ce projet est publié tel qu'il a été soumis à l'évaluation (note obtenue : **18.50/20**). Il peut donc comporter des erreurs ou des approximations, qui n'ont pas été corrigées depuis.

📊 **[Support de présentation (PDF)](presentation.pdf)** · 📈 **[Fichier d’étalonnage (XLSX)](etalonnage.xlsx)**

## Sommaire

1. [Cahier des charges](#cahier-des-charges)
2. [Équipe](#équipe)
3. [Matériel](#matériel)
4. [Fonctionnement du programme](#fonctionnement-du-programme)
5. [Étalonnage](#étalonnage)
6. [Problèmes rencontrés](#problèmes-rencontrés)
7. [Limites connues](#limites-connues)
8. [Pistes d’amélioration](#pistes-damélioration)
9. [Organisation du dépôt](#organisation-du-dépôt)
10. [Crédits](#crédits)

## Cahier des charges

- S’exécuter en continu
- Afficher la force mesurée sur l’écran OLED
- Déclencher une alerte sonore en cas de dépassement du seuil
- Régler le seuil avec un potentiomètre et l’afficher sur l’écran
- Enregistrer une valeur à l’appui sur un bouton poussoir et l’afficher
- Envoyer sur le port série la mesure actuelle, la valeur enregistrée, le seuil et l’état d’alarme

## Équipe

Clément Chataigner · [LinkedIn](https://www.linkedin.com/in/clement-chataigner/)  
Cyprien Deveze · [LinkedIn](https://www.linkedin.com/in/cyprien-deveze/)

## Matériel

| Élément | Rôle | Broche |
|---|---|---|
| Capteur de force Grove 101020553 | Mesure | A1 |
| Potentiomètre | Réglage du seuil | A0 |
| Bouton poussoir | Enregistrement d’une valeur | D4 |
| Buzzer | Alerte sonore | D5 |
| LED | Intensité liée à la force | D6 |
| Écran OLED | Affichage | I²C |

Outils : IDE Arduino (bibliothèque `Arduino_SensorKit`), Excel pour l’étalonnage et un jeu de masses étalons.

## Fonctionnement du programme

```mermaid
flowchart TD
    A["Lecture du capteur"] --> B{"Valeur brute > 640 ?"}
    B -- "oui" --> C["Hors gamme"]
    B -- "non" --> D["Conversion en newtons"]
    C --> E["Lecture du seuil et du bouton"]
    D --> E
    E --> F{"Force ≥ seuil ?"}
    F -- "oui" --> G["Mélodie sur le buzzer"]
    F -- "non" --> H["LED et écran OLED"]
    G --> H
    H --> A
```

- **Seuil** : la position du potentiomètre est convertie avec la fonction `map` en un seuil de 0,2 à 20 N.
- **LED** : son intensité suit la valeur brute du capteur.
- **Écran OLED** : le seuil, la valeur enregistrée et la force actuelle (ou « Hors gamme ») sont affichés sur des lignes séparées.

## Étalonnage

La réponse du capteur n’est pas linéaire : il a été étalonné avec des masses connues. La force appliquée est calculée par :

```math
F = m \times g \qquad \text{avec} \qquad g = 9{,}81\ \mathrm{m/s^2}
```

| Masse (g) | Force (N) | Valeur brute |
|---:|---:|---:|
| 30 | 0,29 | 190 |
| 40 | 0,39 | 330 |
| 50 | 0,49 | 470 |
| 80 | 0,78 | 515 |
| 100 | 0,98 | 535 |
| 120 | 1,18 | 560 |
| 150 | 1,47 | 580 |
| 170 | 1,67 | 590 |
| 200 | 1,96 | 605 |
| 250 | 2,45 | 615 |
| 300 | 2,94 | 625 |
| 350 | 3,43 | 630 |
| 400 | 3,92 | 635 |
| 450 | 4,41 | 640 |

Le programme utilise une droite définie à la main (*N* : valeur brute lue par l’Arduino, *F* en newtons) :

```math
F = 0{,}009156 \times N + 0{,}002887
```

## Problèmes rencontrés

- **Gamme incomplète** : la masse maximale testée, 450 g, ne représente qu’environ 4,4 N sur les 20 N du capteur.
- **Masses trop larges** : elles reposaient sur les bords du capteur. Un petit disque de papier a servi à centrer l’effort, mais il s’écrasait sous les masses les plus lourdes.
- **Choix du modèle** : les courbes de tendance d’Excel n’ont pas permis de retenir un modèle satisfaisant.

## Limites connues

- L’ordonnée à l’origine de la droite est erronée. La droite passant par les deux points extrêmes est la suivante, soit un décalage d’environ 1,45 N avec celle du programme :

```math
F = 0{,}009156 \times N - 1{,}445
```

- Même corrigée, une droite reste une approximation grossière : l’écart avec les mesures atteint environ 2,5 N.
- La mesure n’est exploitable que jusqu’à une valeur brute de 640.

## Pistes d’amélioration

- Ajuster un modèle non linéaire, ou interpoler entre les points d’étalonnage
- Utiliser un poussoir qui concentre l’effort sur la zone sensible
- Étalonner sur toute la gamme du capteur
- Remplacer la mélodie bloquante par une alerte qui n’interrompt pas les mesures

## Organisation du dépôt

```
├── etalonnage.xlsx 
├── presentation.pdf
└── README.md
```

## Crédits

La lecture de la mélodie reprend du code du dépôt [arduino-songs](https://github.com/robsoncouto/arduino-songs) de Robson Couto.
