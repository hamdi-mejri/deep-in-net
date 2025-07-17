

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
---

## 🧪 Exercice 2 — Comprendre les équipements réseau : switch vs hub

### 📘 Connaissances acquises

#### 🧠 Fonction d’un **switch** et d’un **hub**

- **Switch** :
  - C’est un équipement réseau intelligent qui permet de connecter plusieurs appareils (PC, imprimantes, etc.) dans un réseau local.
  - Il **apprend** quelles adresses MAC sont connectées à quels ports.
  - Il **redirige les données uniquement vers le port concerné**, ce qui réduit le trafic inutile.

- **Hub** :
  - C’est un équipement plus ancien et plus simple.
  - Il **diffuse chaque paquet à tous les ports** (broadcast), peu importe le destinataire.
  - Cela génère **beaucoup de collisions** et du trafic inutile.

---

#### 🔍 Différences entre un switch et un hub

| Critère                | Switch                             | Hub                              |
|------------------------|-------------------------------------|-----------------------------------|
| Fonctionnement         | Intelligent (redirige selon l’adresse MAC) | Bête (diffuse partout)           |
| Performance            | Élevée                              | Faible (risque de collision)      |
| Sécurité               | Meilleure (données envoyées uniquement au destinataire) | Faible (tout le monde reçoit)   |
| Utilisation moderne    | Oui (standard actuel)               | Non (obsolète, usage éducatif)    |

---

#### 📚 Couche du modèle OSI utilisée

| Équipement | Couche OSI              |
|------------|-------------------------|
| **Switch** | Couche 2 – Liaison de données (Data Link) |
| **Hub**    | Couche 1 – Physique     |

- Le **hub** transmet simplement le signal électrique sans traitement.
- Le **switch** lit l’adresse MAC et agit au niveau des trames, d’où son fonctionnement à la couche 2.

---

### 🛠️ Étapes réalisées

1. Ajout d’un **hub** et d’un **switch** dans Cisco Packet Tracer.
2. Connexion de plusieurs PC aux deux dispositifs pour observer les différences.
3. Envoi de pings entre les machines :
   - Avec le **hub**, toutes les machines reçoivent les données → bruit réseau.
   - Avec le **switch**, seul le destinataire reçoit les données.
4. Observation du trafic réseau avec les **bulles animées** dans Packet Tracer (simulation mode).

---

### 📐 Architecture testée

- **Dispositifs utilisés** :
  - 1 hub  (exercice 2A)
  - 1 switch (exercice 2B)
  - 3 PC
- **Type de câblage** : câble RJ-45 droit
- **Aucune configuration IP complexe**, les IP sont fixées manuellement pour les tests (ex : 192.168.1.10, .11, .12)

---

### ✅ Résultat attendu

- Le **switch** dirige les données uniquement au bon destinataire.
- Le **hub** diffuse les données à toutes les machines.
- Visualisation claire de la **différence de comportement et de performance**.

---

![image](./screenshots/Ex2.png)---

## 🧪 Exercice 3 — Comprendre les services et protocoles réseau

### 📘 Connaissances acquises

#### 🖥️ Qu’est-ce qu’un **serveur** ?

Un **serveur** est un ordinateur ou dispositif spécialisé qui fournit des **services** à d’autres machines (les **clients**) sur un réseau.  
Exemples de services : attribution d’adresses IP (DHCP), résolution de noms (DNS), hébergement web (HTTP/HTTPS), transfert de fichiers (FTP), etc.

---

#### 📡 **DHCP** (Dynamic Host Configuration Protocol)

- Permet d’**attribuer automatiquement** une adresse IP à chaque appareil du réseau.
- Le **serveur DHCP** gère un **pool d’adresses** et fournit aussi le masque de sous-réseau, la passerelle, et le DNS.
- Gagne du temps et **évite les conflits d’adresses** manuelles.

---

#### 🌐 **DNS** (Domain Name System)

- Sert à **traduire un nom de domaine** (ex. `google.com`) en adresse IP (ex. `142.250.184.206`).
- Fonctionne comme un **annuaire du web**.
- Facilite la navigation humaine en remplaçant les IP par des noms.

---

#### 🌍 **HTTP** (HyperText Transfer Protocol)

- Protocole utilisé pour **transférer des pages web** non sécurisées.
- Fonctionne sur le **port 80**.
- Les échanges de données ne sont **pas chiffrés**.

---

#### 🔒 **HTTPS** (HTTP Secure)

- Version sécurisée de HTTP, avec **chiffrement SSL/TLS**.
- Utilisé pour protéger les données sensibles (mots de passe, paiements...).
- Fonctionne sur le **port 443**.
- 🔐 **Différence** avec HTTP : les données échangées sont **chiffrées**, donc illisibles pour un attaquant.

---

#### 📁 **FTP** (File Transfer Protocol)

- Utilisé pour **transférer des fichiers** entre un client et un serveur.
- Fonctionne en deux canaux :
  - **Port 21** : commande (contrôle)
  - **Port 20** : données (en mode actif)
- Nécessite une **authentification** (nom d’utilisateur et mot de passe)

---

#### 🧵 **TCP vs UDP**

| Protocole | Type de communication     | Fiable ? | Ordre garanti ? | Exemple d’usage              |
|-----------|----------------------------|----------|------------------|-------------------------------|
| **TCP**   | Orienté connexion           | ✅ Oui   | ✅ Oui           | Web (HTTPS), FTP, Email       |
| **UDP**   | Sans connexion (rapide)     | ❌ Non   | ❌ Non           | Vidéo en streaming, DNS       |

- **TCP** assure la **fiabilité** de la transmission (retransmission en cas de perte).
- **UDP** est plus **rapide**, mais moins fiable.

---

#### 🧱 Couches du modèle OSI pour TCP & UDP

- TCP et UDP fonctionnent à la **couche 4 (transport)** du modèle OSI.

---

#### 🎯 Qu’est-ce qu’un **port réseau** ?

- Un **port** est un **point logique** d’entrée/sortie pour les communications réseau sur un appareil.
- Il permet à plusieurs services de fonctionner en parallèle sur une même IP.

---

#### 📌 Ports et couches OSI associées

| Protocole | Port      | OSI Layer     |
|-----------|-----------|---------------|
| DHCP      | 67 (serveur), 68 (client) | Couche 7 (application) + 4 (transport UDP) |
| DNS       | 53        | Couche 7 + 4 (UDP/TCP)         |
| HTTP      | 80        | Couche 7 + 4 (TCP)             |
| HTTPS     | 443       | Couche 7 + 4 (TCP)             |
| FTP       | 21 (commande), 20 (données) | Couche 7 + 4 (TCP)     |

---

#### 🗂️ Types d’enregistrements DNS

| Type d’enregistrement | Fonction                                         |
|------------------------|--------------------------------------------------|
| **A**                  | Associe un nom de domaine à une adresse IPv4     |
| **AAAA**               | Associe un nom de domaine à une adresse IPv6     |
| **CNAME**              | Crée un **alias** pour un autre nom de domaine   |
| **MX**                 | Sert à rediriger le courrier électronique        |
| **NS**                 | Indique le serveur DNS faisant autorité          |

---

### 🛠️ Étapes réalisées

1. Ajout et configuration de plusieurs **serveurs** dans Packet Tracer :
   - DHCP : attribution automatique des IP aux PC
   - DNS : enregistrement A et CNAME pour des noms personnalisés
   - FTP : transfert de fichiers avec un utilisateur et droits (RWDNL)
   - HTTP/HTTPS : affichage d’une page web sécurisée (avec "Bonjour")
2. Configuration manuelle et automatique des IP (via DHCP)
3. Test des protocoles via navigateur, invite de commande (`ping`, `ftp`, `nslookup`)
4. Analyse des **couches OSI** impliquées dans chaque service

---

### 📐 Architecture mise en place

- **Dispositifs** :
  - 1 serveur DHCP
  - 1 serveur DNS
  - 1 serveur FTP
  - 1 serveur HTTP/HTTPS
  - Plusieurs PC clients
- **Adresses IP** :  
  - DHCP attribue de `192.168.1.10` à `192.168.1.60`
  - Serveurs configurés avec des IP **statiques** (ex : 192.168.1.99, .100, .101...)
- **Câblage** : RJ-45 droit entre les hôtes et le switch

---

### ✅ Résultat attendu

- Les clients obtiennent automatiquement leur IP (DHCP fonctionne)
- Les noms personnalisés sont résolus (DNS fonctionne)
- Le serveur HTTPS affiche la page sécurisée "Bonjour"
- Les transferts FTP sont fonctionnels avec droits utilisateur
- Tous les services fonctionnent sur leurs ports standards
- Les communications sont bien réparties sur les bonnes **couches OSI**

---


![image](./screenshots/Ex2.png)
## Exo04
## Exo05
## Exo06
## Exo07
## Exo08