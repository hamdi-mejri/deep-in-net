

# Projet Réseaux - TP Packet Tracer

Ce dossier contient une série d’exercices réalisés dans le cadre de notre apprentissage des fondamentaux réseaux avec Cisco Packet Tracer. Chaque exercice est documenté avec les connaissances acquises, les étapes de réalisation, et une description claire de l’architecture mise en place.

---

## 🧪 Exercice 1 — Comprendre le câblage réseau

### 📘 Connaissances acquises

#### 🔌 Qu'est-ce que le câble RJ-45 ?

Le câble RJ-45 (Registered Jack 45) est le connecteur standard utilisé pour les câbles réseau Ethernet (catégories 5e, 6, etc.). Il permet la transmission de données entre des équipements réseau tels que des ordinateurs, des routeurs, des switches, etc.  
- Il comporte **8 broches** (4 paires torsadées).  
- Il se branche généralement dans un port Ethernet (prise réseau).

#### 🧵 Différence entre un câble RJ-45 **droit** (straight-through) et un câble **croisé** (crossover)

| Type de câble        | Utilisation principale                            | Description technique                                 |
|----------------------|---------------------------------------------------|--------------------------------------------------------|
| **Droit (Straight)** | PC ↔ Switch / Routeur ↔ Switch                   | Les fils de chaque extrémité sont connectés de façon identique. |
| **Croisé (Crossover)** | PC ↔ PC / Switch ↔ Switch                        | Les paires d’émission et de réception sont inversées sur une des extrémités. |

🔎 Aujourd’hui, la plupart des équipements sont dotés de ports **auto-MDI/MDI-X**, ce qui permet d’utiliser un câble droit même pour des connexions autrefois réservées aux câbles croisés.

---

### 🛠️ Étapes réalisées

1. Création d’un petit réseau simple entre deux PC.
2. Utilisation d’un câble **RJ-45 croisé** pour relier directement deux PC.
3. Utilisation d’un câble **RJ-45 droit** pour relier un PC à un switch.
4. Observation du **signal de connexion** et des **LEDs d’activité**.
5. Vérification de la connectivité à l’aide de la commande `ping`.

---

### 📐 Architecture mise en place

- **Dispositifs utilisés** :
  - 2 ordinateurs (PC-PT)
  - 1 switch (optionnel pour tests complémentaires)
- **Câbles** :
  - RJ-45 droit : PC ↔ Switch
  - RJ-45 croisé : PC ↔ PC
- **Aucune configuration IP nécessaire** pour ce test matériel.

---

### ✅ Résultat attendu

- Le **câble droit** fonctionne entre un PC et un switch.
- Le **câble croisé** permet la communication directe entre deux PC.
- La connectivité réseau est visible via les **LEDs** et confirmée par un `ping` si IPs sont attribuées.

---



![image](./screenshots/Ex1.png)
## Exo02
## Exo03
## Exo04
## Exo05
## Exo06
## Exo07
## Exo08