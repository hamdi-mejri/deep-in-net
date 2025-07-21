

# Projet Réseaux - TP Packet Tracer

Ce dossier contient une série d’exercices réalisés dans le cadre de notre apprentissage des fondamentaux réseaux avec Cisco Packet Tracer. Chaque exercice est documenté avec les connaissances acquises, les étapes de réalisation, et une description claire de l’architecture mise en place.

---

## 🧪 Exercice 1 — Comprendre le câblage réseau
### 🎯 Objectif de l’exercice :

Tester la communication directe entre deux PC à l’aide d’un câble RJ-45 croisé. Comprendre l’usage des différents types de câbles et valider la connectivité avec un ping.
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

## 📊 Topologie réseau

[PC0] 192.168.1.3 ↔ 192.168.1.4 [PC1] ← câble croisé

[PC2] 192.168.13.81 ↔ 192.168.13.82 [PC3] ← câble croisé

[PC4] 192.168.13.253 ↔ 192.168.13.254 [PC5] ← câble croisé

### 🛠️ Étapes réalisées

1. Création d’un petit réseau simple entre deux PC.
2. Utilisation d’un câble **RJ-45 croisé** pour relier directement deux PC.
3. Observation du **signal de connexion** et des **LEDs d’activité**.
4. Vérification de la connectivité à l’aide de la commande `ping`.

---

### 📐 Architecture mise en place

- **Dispositifs utilisés** :
  - 6 ordinateurs (PC-PT)
 
- **Câbles** :
  - RJ-45 croisé : PC ↔ PC

---

### ✅ Résultat attendu

- Le **câble droit** fonctionne entre un PC et un switch.
- Le **câble croisé** permet la communication directe entre deux PC.
- La connectivité réseau est visible via les **LEDs** et confirmée par un `ping` si IPs sont attribuées.

---



![image](./screenshots/Ex1.png)
---

## 🧪 Exercice 2 — Comprendre les équipements réseau : switch vs hub
### 🎯 Objectif de l’exercice :

Comparer le fonctionnement d’un hub et d’un switch dans un réseau local simple. Observer la gestion du trafic et l’impact sur les performances lors de la communication entre plusieurs PC.


### Schéma réseau

        +----------+                +----------+
        |   Hub    |                |  Switch  |
        +----------+                +----------+
        |  |  |  |  |              |  |  |  |  |
       PC PC PC PC PC            PC PC PC PC PC

Chaque PC est connecté au hub et au switch (séparément).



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
### 🎯 Objectif de l’exercice :

Configurer un réseau local avec plusieurs serveurs (DHCP, DNS, FTP, HTTP/HTTPS) et des clients connectés via un switch. Valider le bon fonctionnement des services réseau et la communication correcte entre les machines.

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


![image](./screenshots/Ex3.png)
# 🧪  Exercice 4  :Configuration d'un Routeur avec Packet Tracer



## 🎯 Objectif de l'exercice
Connecter deux PC situés sur des sous-réseaux différents via un routeur et configurer la communication entre eux.

## 📊 Topologie réseau

```
PC0 (192.168.1.2/30) ────── Fa0/0 [ROUTEUR] Fa0/1 ────── PC1 (192.168.2.2/30)
       │                                                        │
   Sous-réseau                                             Sous-réseau
  192.168.1.0/30                                          192.168.2.0/30
```

### 🔧 Équipements
- **PC0** : 192.168.1.2/30 (sous-réseau 192.168.1.0/30)
- **PC1** : 192.168.2.2/30 (sous-réseau 192.168.2.0/30)
- **Routeur** : Interfaces Fa0/0 et Fa0/1

## ⚙️ Configuration étape par étape

### 1️⃣ Création de la topologie
1. Ouvrir **Packet Tracer**
2. Ajouter **2 PC** et **1 routeur** (série 2811 ou similaire)
3. Connecter **PC0** à l'interface **Fa0/0** du routeur avec un câble droit
4. Connecter **PC1** à l'interface **Fa0/1** du routeur avec un câble droit

### 2️⃣ Configuration des PC

#### 🖥️ PC0 :
| Paramètre | Valeur |
|-----------|--------|
| **Adresse IP** | `192.168.1.2` |
| **Masque de sous-réseau** | `255.255.255.252` (/30) |
| **Passerelle par défaut** | `192.168.1.1` |

#### 🖥️ PC1 :
| Paramètre | Valeur |
|-----------|--------|
| **Adresse IP** | `192.168.2.2` |
| **Masque de sous-réseau** | `255.255.255.252` (/30) |
| **Passerelle par défaut** | `192.168.2.1` |

### 3️⃣ Configuration du routeur

#### 🔐 Accès au routeur :
```cisco
Router> enable
Router# configure terminal
```

#### 🔌 Configuration de l'interface Fa0/0 :
```cisco
Router(config)# interface FastEthernet0/0
Router(config-if)# ip address 192.168.1.1 255.255.255.252
Router(config-if)# no shutdown
Router(config-if)# exit
```

#### 🔌 Configuration de l'interface Fa0/1 :
```cisco
Router(config)# interface FastEthernet0/1
Router(config-if)# ip address 192.168.2.1 255.255.255.252
Router(config-if)# no shutdown
Router(config-if)# exit
```

#### 💾 Sauvegarde de la configuration :
```cisco
Router(config)# exit
Router# copy running-config startup-config
```

### 4️⃣ Vérification de la configuration

#### ✅ Vérifier les interfaces :
```cisco
Router# show ip interface brief
```

#### 🗺️ Vérifier la table de routage :
```cisco
Router# show ip route
```

#### 🔍 Tester la connectivité :
- Depuis **PC0** : `ping 192.168.2.2`
- Depuis **PC1** : `ping 192.168.1.2`

---

## 📚 Concepts théoriques

### 🤖 Qu'est-ce qu'un routeur et quel est son rôle ?

Un **routeur** est un équipement réseau qui fonctionne au niveau 3 (couche réseau) du modèle OSI. Son rôle principal est de :

- 🗺️ **Router les paquets** entre différents réseaux en analysant les adresses IP de destination
- 🔗 **Interconnecter des réseaux** ayant des adresses IP différentes
- 🧠 **Prendre des décisions de routage** basées sur sa table de routage
- 📦 **Fragmenter et reassembler** les paquets si nécessaire
- 🛡️ **Filtrer le trafic** selon les règles de sécurité configurées

### ⚡ Différences entre commutateur (switch) et routeur

| 📊 Caractéristique | 🔄 Commutateur (Switch) | 🌐 Routeur (Router) |
|---------------------|-------------------------|-------------------|
| **🏗️ Couche OSI** | Couche 2 (Liaison de données) | Couche 3 (Réseau) |
| **🏷️ Adressage** | Adresses MAC | Adresses IP |
| **🌍 Domaine** | Domaine de diffusion unique | Sépare les domaines de diffusion |
| **⚙️ Fonction** | Commutation de trames | Routage de paquets |
| **📍 Portée** | Réseau local (LAN) | Interconnexion de réseaux |
| **📋 Table** | Table d'adresses MAC | Table de routage |

### 🏗️ Couche OSI du routeur

Le routeur opère principalement à la **couche 3 (Réseau)** du modèle OSI car :

- 🔍 Il analyse les **adresses IP** des paquets
- 🎯 Il prend des **décisions de routage** basées sur les adresses réseau
- 📊 Il maintient une **table de routage** avec les informations sur les réseaux accessibles
- ✏️ Il peut modifier l'**en-tête IP** (TTL, fragmentation, etc.)

> **💡 Note :** Le routeur interagit aussi avec :
> - **Couche 1 (Physique)** : Transmission des signaux électriques
> - **Couche 2 (Liaison)** : Gestion des trames Ethernet sur chaque interface

---

## 🔍 Analyse des sous-réseaux

### 🌐 Sous-réseau 192.168.1.0/30 :
| Élément | Valeur |
|---------|--------|
| **🏠 Adresse réseau** | `192.168.1.0` |
| **🎭 Masque** | `255.255.255.252` |
| **✅ Adresses utilisables** | `192.168.1.1` et `192.168.1.2` |
| **📢 Adresse de diffusion** | `192.168.1.3` |

### 🌐 Sous-réseau 192.168.2.0/30 :
| Élément | Valeur |
|---------|--------|
| **🏠 Adresse réseau** | `192.168.2.0` |
| **🎭 Masque** | `255.255.255.252` |
| **✅ Adresses utilisables** | `192.168.2.1` et `192.168.2.2` |
| **📢 Adresse de diffusion** | `192.168.2.3` |

---

## 🛠️ Dépannage courant

### ⚠️ Problèmes possibles :

1. **🔴 Interfaces down** : Vérifier `no shutdown`
2. **🔧 Mauvaise configuration IP** : Vérifier les adresses et masques
3. **🚪 Pas de passerelle** : Configurer la passerelle par défaut sur les PC
4. **🔌 Câblage incorrect** : Utiliser des câbles droits pour PC-Routeur

### 🔧 Commandes de diagnostic :
```cisco
show ip interface brief
show ip route
ping [destination]
traceroute [destination]
```

---

## 🎯 Résultat attendu

✅ Après configuration, **PC0** et **PC1** doivent pouvoir communiquer entre eux malgré qu'ils soient sur des sous-réseaux différents, le routeur faisant office de passerelle entre les deux réseaux.

### 🧪 Test de validation :
- **PC0** peut ping **PC1** : `ping 192.168.2.2` ✅
- **PC1** peut ping **PC0** : `ping 192.168.1.2` ✅

---

![image](./screenshots/Ex4.png)
# 🧪  Exercice 5  :Interconnexion de deux sous-réseaux


## 📋 Description de l'exercice

L'objectif de cet exercice est de configurer un réseau composé de **deux sous-réseaux** distincts. Chaque sous-réseau contient **5 PC** connectés à un **switch**, et les deux switches sont reliés à un **routeur**. Le but est de permettre la **communication entre les PC des deux sous-réseaux** via le routeur.

## ⚙️ Matériel requis

- **10 ordinateurs** (PC1 à PC10)
- **2 switches**
- **1 routeur** (par exemple : Router-PT)
- **Des câbles droits** (Copper Straight-Through)

## 🔌 Architecture réseau

```
PC1 ──┐
PC2 ──┤
PC3 ──┼── Switch1 ──── GigabitEthernet0/0 ──┐
PC4 ──┤                                      │
PC5 ──┘                                      │
                                         ROUTEUR
PC6 ──┐                                      │
PC7 ──┤                                      │
PC8 ──┼── Switch2 ──── GigabitEthernet0/1 ──┘
PC9 ──┤
PC10 ─┘
```

### Connexions détaillées :
- **PC1 à PC5** sont connectés à **Switch1**
- **PC6 à PC10** sont connectés à **Switch2**
- **Switch1** est connecté à l'interface **GigabitEthernet0/0** du routeur
- **Switch2** est connecté à l'interface **GigabitEthernet0/1** du routeur

## 📡 Plan d'adressage IP

### ✅ Sous-réseau 1
- **Plage** : `192.168.1.0/29` (masque : `255.255.255.248`)
- **Adresses disponibles** : `192.168.1.1` à `192.168.1.6`
- **Configuration des PC** :
  - PC1 : `192.168.1.1`
  - PC2 : `192.168.1.2`
  - PC3 : `192.168.1.3`
  - PC4 : `192.168.1.4`
  - PC5 : `192.168.1.5`
- **IP du routeur (Gig0/0)** : `192.168.1.6`
- **Passerelle par défaut** pour PC1–PC5 : `192.168.1.6`

### ✅ Sous-réseau 2
- **Plage** : `192.168.1.192/27` (masque : `255.255.255.224`)
- **Adresses disponibles** : `192.168.1.193` à `192.168.1.222`
- **Configuration des PC** :
  - PC6 : `192.168.1.193`
  - PC7 : `192.168.1.198`
  - PC8 : `192.168.1.195`
  - PC9 : `192.168.1.196`
  - PC10 : `192.168.1.197`
- **IP du routeur (Gig0/1)** : `192.168.1.194`
- **Passerelle par défaut** pour PC6–PC10 : `192.168.1.194`

## 🔧 Étapes de configuration

### 1. Configuration des PC

Pour chaque PC, aller dans **Desktop > IP Configuration** et configurer :

#### Sous-réseau 1 (PC1 à PC5)
| PC | Adresse IP | Masque de sous-réseau | Passerelle par défaut |
|----|------------|----------------------|----------------------|
| PC1 | 192.168.1.1 | 255.255.255.248 | 192.168.1.6 |
| PC2 | 192.168.1.2 | 255.255.255.248 | 192.168.1.6 |
| PC3 | 192.168.1.3 | 255.255.255.248 | 192.168.1.6 |
| PC4 | 192.168.1.4 | 255.255.255.248 | 192.168.1.6 |
| PC5 | 192.168.1.5 | 255.255.255.248 | 192.168.1.6 |

#### Sous-réseau 2 (PC6 à PC10)
| PC | Adresse IP | Masque de sous-réseau | Passerelle par défaut |
|----|------------|----------------------|----------------------|
| PC6 | 192.168.1.193 | 255.255.255.224 | 192.168.1.194 |
| PC7 | 192.168.1.198 | 255.255.255.224 | 192.168.1.194 |
| PC8 | 192.168.1.195 | 255.255.255.224 | 192.168.1.194 |
| PC9 | 192.168.1.196 | 255.255.255.224 | 192.168.1.194 |
| PC10 | 192.168.1.197 | 255.255.255.224 | 192.168.1.194 |

### 2. Configuration du routeur

Accéder au CLI du routeur et exécuter les commandes suivantes :

```bash
# Entrer en mode configuration
Router> enable
Router# configure terminal

# Configuration de l'interface GigabitEthernet0/0 (Sous-réseau 1)
Router(config)# interface GigabitEthernet0/0
Router(config-if)# ip address 192.168.1.6 255.255.255.248
Router(config-if)# no shutdown
Router(config-if)# exit

# Configuration de l'interface GigabitEthernet0/1 (Sous-réseau 2)
Router(config)# interface GigabitEthernet0/1
Router(config-if)# ip address 192.168.1.194 255.255.255.224
Router(config-if)# no shutdown
Router(config-if)# exit

# Sortir du mode configuration
Router(config)# exit

# Sauvegarder la configuration
Router# write memory
```

### 3. Vérification de la configuration

#### Vérifier les interfaces du routeur :
```bash
Router# show ip interface brief
```

#### Vérifier la table de routage :
```bash
Router# show ip route
```

## 🧪 Tests de connectivité

### Test 1 : Communication intra-sous-réseau
Tester la communication entre les PC du même sous-réseau :
- **PC1** ping **PC5** : `ping 192.168.1.5`
- **PC6** ping **PC10** : `ping 192.168.1.197`

### Test 2 : Communication inter-sous-réseaux
Tester la communication entre les PC de sous-réseaux différents :
- **PC1** ping **PC6** : `ping 192.168.1.193`
- **PC4** ping **PC9** : `ping 192.168.1.196`
- **PC5** ping **PC7** : `ping 192.168.1.198`

## ✅ Résultat attendu

- **✓** Les PC du même sous-réseau peuvent se pinguer
- **✓** La communication inter-sous-réseaux (ex : PC1 ↔ PC6) est possible via le routeur
- **✓** Le routeur fait office de passerelle entre les deux sous-réseaux

## 🔍 Dépannage

### Problèmes courants et solutions :

1. **Ping échoue entre PC du même sous-réseau**
   - Vérifier les adresses IP et masques
   - Vérifier les câbles et connexions

2. **Ping échoue entre sous-réseaux**
   - Vérifier la configuration des interfaces du routeur
   - Vérifier que les passerelles par défaut sont correctes
   - S'assurer que les interfaces du routeur sont activées (`no shutdown`)

3. **Interface du routeur "down"**
   - Exécuter `no shutdown` sur l'interface concernée
   - Vérifier les connexions physiques

### Commandes utiles pour le dépannage :

```bash
# Vérifier l'état des interfaces
Router# show ip interface brief

# Vérifier la connectivité depuis le routeur
Router# ping 192.168.1.1
Router# ping 192.168.1.193

# Afficher la configuration en cours
Router# show running-config
```

## 📝 Notes importantes

- Les adresses IP doivent être configurées manuellement sur chaque PC
- Le routeur doit avoir une interface dans chaque sous-réseau
- Les switches n'ont pas besoin de configuration IP (ils fonctionnent en couche 2)
- Toujours sauvegarder la configuration du routeur avec `write memory`

## 🎯 Objectifs pédagogiques

À la fin de cet exercice, vous devriez comprendre :
- Le concept de sous-réseaux et de masques de sous-réseau
- Le rôle d'un routeur dans l'interconnexion de réseaux
- La configuration d'interfaces réseau
- Les tests de connectivité avec la commande ping
- L'importance des passerelles par défaut

![image](./screenshots/Ex5.png)
# 🧪 Exercice 6: Routage Statique entre deux Réseaux

## 📋 Description de l'exercice

Cet exercice Packet Tracer illustre les **fondamentaux du routage statique** en simulant la communication entre deux réseaux locaux distincts connectés par une liaison série. L'objectif principal est de comprendre comment configurer manuellement les routes pour permettre la communication inter-réseau.

## 🏗️ Architecture du réseau

### Topologie physique
```
[PC1] ---- [Router1] ===== [Router2] ---- [PC2]
   |           |              |              |
   |           |              |              |
192.168.1.0/24 |         10.10.0.0/30      | 192.168.2.0/24
```

### Configuration des équipements

| Équipement | Interface | Adresse IP | Masque de sous-réseau | Rôle |
|------------|-----------|------------|----------------------|------|
| PC1 | Ethernet | 192.168.1.2 | 255.255.255.0 (/24) | Station de travail |
| Router1 | FastEthernet | 192.168.1.1 | 255.255.255.0 (/24) | Passerelle LAN1 |
| Router1 | Serial (DCE) | 10.10.0.1 | 255.255.255.252 (/30) | Liaison WAN |
| Router2 | Serial | 10.10.0.2 | 255.255.255.252 (/30) | Liaison WAN |
| Router2 | FastEthernet | 192.168.2.254 | 255.255.255.0 (/24) | Passerelle LAN2 |
| PC2 | Ethernet | 192.168.2.1 | 255.255.255.0 (/24) | Station de travail |

## 🧭 Le rôle des tables de routage

### Qu'est-ce qu'une table de routage ?

Une **table de routage** est une structure de données stockée dans un routeur qui détermine le chemin optimal pour acheminer les paquets vers leur destination. Elle contient des entrées qui associent :

- **Réseau de destination** : Le réseau vers lequel le paquet doit être acheminé
- **Masque de sous-réseau** : Définit la taille du réseau
- **Passerelle suivante (Next Hop)** : L'adresse IP du prochain routeur vers la destination
- **Interface de sortie** : L'interface physique par laquelle envoyer le paquet

### Tables de routage de notre exercice

**Table de routage de Router1 :**
```
Réseau de destination    Masque           Passerelle suivante    Interface
192.168.1.0             255.255.255.0    Directement connecté   FastEthernet
10.10.0.0               255.255.255.252  Directement connecté   Serial
192.168.2.0             255.255.255.0    10.10.0.2             Serial
```

**Table de routage de Router2 :**
```
Réseau de destination    Masque           Passerelle suivante    Interface
192.168.2.0             255.255.255.0    Directement connecté   FastEthernet
10.10.0.0               255.255.255.252  Directement connecté   Serial
192.168.1.0             255.255.255.0    10.10.0.1             Serial
```

## ⚠️ Problèmes rencontrés et solutions

### Problème 1 : Absence de communication inter-réseau

**Symptôme :** PC1 ne peut pas pinguer PC2 et vice versa

**Cause :** Sans configuration de routage statique, chaque routeur ne connaît que ses réseaux directement connectés. Router1 ne sait pas comment atteindre le réseau 192.168.2.0/24, et Router2 ne sait pas comment atteindre le réseau 192.168.1.0/24.

**Solution appliquée :**
- Sur Router1 : `ip route 192.168.2.0 255.255.255.0 10.10.0.2`
- Sur Router2 : `ip route 192.168.1.0 255.255.255.0 10.10.0.1`

### Problème 2 : Configuration incorrecte des passerelles

**Symptôme :** Les PC peuvent communiquer localement mais pas à l'extérieur de leur réseau

**Cause :** Passerelle par défaut mal configurée sur les PC ou interfaces routeur mal adressées

**Solutions :**
- Vérifier que PC1 a 192.168.1.1 comme passerelle par défaut
- Vérifier que PC2 a 192.168.2.254 comme passerelle par défaut
- S'assurer que les interfaces des routeurs sont dans les bons réseaux

### Problème 3 : Liaison série non fonctionnelle

**Symptôme :** Les routeurs ne peuvent pas se pinguer mutuellement

**Cause :** Configuration incorrecte de la liaison série ou clock rate manquant

**Solutions :**
- Configurer le clock rate sur l'interface DCE (Router1) : `clock rate 64000`
- Vérifier que les deux interfaces série sont activées : `no shutdown`
- S'assurer que les adresses IP de la liaison WAN sont dans le même réseau

## 🔧 Commandes de configuration détaillées

### Configuration de Router1
```cisco
Router1(config)# interface fastethernet 0/0
Router1(config-if)# ip address 192.168.1.1 255.255.255.0
Router1(config-if)# no shutdown

Router1(config-if)# interface serial 0/0/0
Router1(config-if)# ip address 10.10.0.1 255.255.255.252
Router1(config-if)# clock rate 64000
Router1(config-if)# no shutdown

Router1(config)# ip route 192.168.2.0 255.255.255.0 10.10.0.2
```

### Configuration de Router2
```cisco
Router2(config)# interface fastethernet 0/0
Router2(config-if)# ip address 192.168.2.254 255.255.255.0
Router2(config-if)# no shutdown

Router2(config-if)# interface serial 0/0/0
Router2(config-if)# ip address 10.10.0.2 255.255.255.252
Router2(config-if)# no shutdown

Router2(config)# ip route 192.168.1.0 255.255.255.0 10.10.0.1
```

## 📊 Vérification et tests

### Commandes de diagnostic
- `show ip route` : Affiche la table de routage complète
- `show ip interface brief` : Vérifie l'état des interfaces
- `ping [adresse_destination]` : Test de connectivité
- `tracert [adresse_destination]` : Trace le chemin des paquets

### Tests de connectivité attendus
1. **PC1 → PC2** : `ping 192.168.2.1` ✅ Succès
2. **PC2 → PC1** : `ping 192.168.1.2` ✅ Succès
3. **PC1 → Router2** : `ping 192.168.2.254` ✅ Succès
4. **PC2 → Router1** : `ping 192.168.1.1` ✅ Succès

## 🎯 Conclusion : L'importance du routage statique

### Avantages du routage statique

**Contrôle total** : L'administrateur définit explicitement chaque route, offrant une maîtrise complète du flux de données.

**Sécurité renforcée** : Pas d'échange automatique d'informations de routage, réduisant les risques de sécurité.

**Utilisation minimale des ressources** : Aucun protocole de routage dynamique ne consomme de bande passante ou de CPU.

**Prévisibilité** : Le chemin des paquets est déterministe et ne change pas automatiquement.

### Limitations à considérer

**Maintenance manuelle** : Toute modification de topologie nécessite une reconfiguration manuelle.

**Scalabilité limitée** : Devient complexe à gérer sur de grands réseaux.

**Absence de tolérance aux pannes** : Pas de basculement automatique en cas de panne d'une liaison.

### Applications pratiques

Le routage statique est particulièrement adapté pour :
- Les petits réseaux avec une topologie stable
- Les connexions vers des réseaux externes spécifiques
- Les environnements où la sécurité prime sur la flexibilité
- Les liaisons de sauvegarde (backup routes)

Cet exercice démontre l'importance fondamentale du routage dans les réseaux informatiques et constitue une base solide pour comprendre les concepts plus avancés comme le routage dynamique (RIP, OSPF, EIGRP).

![image](./screenshots/Ex6.png)
# 🧪 Exercice 7: Configuration Réseau avec Deux Sous-Réseaux

> Configuration de deux sous-réseaux distincts interconnectés via routeurs avec liaison série

## 🎯 Objectif

Mettre en place une architecture réseau comprenant :
- **Deux sous-réseaux** distincts avec plusieurs équipements
- **Routeurs interconnectés** via liaison série
- **Communication inter-réseaux** fonctionnelle

---

## 🗂️ Topologie Réseau

```
    [Réseau 1 - 192.168.1.6/24]           [Réseau 2 - 192.168.2.1/24]
             |                                        |
    PC1 ─┐   |                             Laptop0 ─┐   |   
    PC2 ─┤   |                             PC6 ─────┤   |   
    PC3 ─┤ Switch1                         PC7 ─────┤ Switch2 
    PC4 ─┤   |                             PC8 ─────┤   |   
    PC5 ─┘   |                                     └─┤   |   
             |                                       |   |   
        Fa0/0|                                  Fa0/0|   
             |                                       |   
        [Routeur1] ←────── Se2/0 ────────→ [Routeur2]   
     Fa0/0: 192.168.1.1       10.10.0.0/30       192.168.2.1 :Fa0/0
     Se2/0: 10.10.0.1                             10.10.0.2 :Se2/0
```

---

## 📋 Plan d'Adressage

### 🏠 Réseau 1 (192.168.1.6/24)
| Équipement | Interface | Adresse IP | Masque | Passerelle |
|------------|-----------|------------|---------|------------|
| 🖥️ **PC1** | Ethernet | `192.168.1.2` | `255.255.255.0` | `192.168.1.1` |
| 🖥️ **PC2** | Ethernet | `192.168.1.3` | `255.255.255.0` | `192.168.1.1` |
| 🖥️ **PC3** | Ethernet | `192.168.1.4` | `255.255.255.0` | `192.168.1.1` |
| 🖥️ **PC4** | Ethernet | `192.168.1.5` | `255.255.255.0` | `192.168.1.1` |
| 🖥️ **PC5** | Ethernet | `192.168.1.6` | `255.255.255.0` | `192.168.1.1` |
| 🔀 **Switch1** | - | - | - | - |
| 🛡️ **Routeur1** | Fa0/0 | `192.168.1.1` | `255.255.255.0` | - |
| 🛡️ **Routeur1** | Se2/0 | `10.10.0.1` | `255.255.255.252` | - |

### 🏢 Réseau 2 (192.168.2.1/24)
| Équipement | Interface | Adresse IP | Masque | Passerelle |
|------------|-----------|------------|---------|------------|
| 💻 **Laptop0** | WiFi/Ethernet | `192.168.2.2` | `255.255.255.0` | `192.168.2.1` |
| 🖥️ **PC6** | Ethernet | `192.168.2.3` | `255.255.255.0` | `192.168.2.1` |
| 🖥️ **PC7** | Ethernet | `192.168.2.4` | `255.255.255.0` | `192.168.2.1` |
| 🖥️ **PC8** | Ethernet | `192.168.2.5` | `255.255.255.0` | `192.168.2.1` |
| 🔀 **Switch2** | - | - | - | - |
| 🛡️ **Routeur2** | Fa0/0 | `192.168.2.1` | `255.255.255.0` | - |
| 🛡️ **Routeur2** | Se2/0 | `10.10.0.2` | `255.255.255.252` | - |

### 🔗 Liaison Inter-Routeurs (10.10.0.1/30)
| Liaison | Réseau | Masque |
|---------|---------|---------|
| **Point-à-Point** | `10.10.0.0/30` | `255.255.255.252` |

---

## ⚙️ Étapes de Configuration

### 1️⃣ Configuration des Équipements Terminaux

#### 🖥️ Configuration PC (Exemple PC1)
```bash
# Configuration IP statique
IP Address: 192.168.1.2
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.1.1
DNS Server: 8.8.8.8 (optionnel)
```

#### 💻 Configuration Laptop0
```bash
# Configuration IP statique
IP Address: 192.168.2.2
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.2.1
DNS Server: 8.8.8.8 (optionnel)
```

### 2️⃣ Configuration Routeur 1

```cisco
Router(config)# hostname Routeur1
Router(config)# interface FastEthernet0/0
Router(config-if)# ip address 192.168.1.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit

Router(config)# interface Serial2/0
Router(config-if)# ip address 10.10.0.1 255.255.255.252
Router(config-if)# clock rate 64000
Router(config-if)# no shutdown
Router(config-if)# exit

# Configuration du routage statique
Router(config)# ip route 192.168.2.0 255.255.255.0 10.10.0.2
```

### 3️⃣ Configuration Routeur 2

```cisco
Router(config)# hostname Routeur2
Router(config)# interface FastEthernet0/0
Router(config-if)# ip address 192.168.2.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit

Router(config)# interface Serial2/0
Router(config-if)# ip address 10.10.0.2 255.255.255.252
Router(config-if)# no shutdown
Router(config-if)# exit

# Configuration du routage statique
Router(config)# ip route 192.168.1.0 255.255.255.0 10.10.0.1
```

---

## 🔍 Tests de Connectivité

### ✅ Tests Locaux (Intra-réseau)
```bash
# Depuis PC1 vers PC5
ping 192.168.1.6

# Depuis Laptop0 vers PC8
ping 192.168.2.5
```

### ✅ Tests Inter-réseaux
```bash
# Depuis PC1 vers Laptop0
ping 192.168.2.2

# Depuis PC8 vers PC1
ping 192.168.1.2
```

### ✅ Test de la liaison série
```bash
# Depuis Routeur1 vers Routeur2
ping 10.10.0.2

# Depuis Routeur2 vers Routeur1
ping 10.10.0.1
```

---

## 🛠️ Dépannage

### 🔧 Commandes de Diagnostic

```cisco
# Vérifier les interfaces
show ip interface brief

# Vérifier la table de routage
show ip route

# Vérifier la connectivité
ping [adresse_ip_destination]

# Vérifier les protocoles
show protocols
```

### ❌ Problèmes Courants

| Problème | Cause Possible | Solution |
|----------|----------------|----------|
| 🚫 Pas de ping local | Interface down | `no shutdown` |
| 🚫 Pas de ping inter-réseau | Route manquante | Vérifier `ip route` |
| 🚫 Liaison série HS | Clock rate manquant | Configurer `clock rate` |
| 🚫 PC ne ping pas gateway | Mauvaise config IP | Vérifier IP/Masque/Gateway |

---

## 📊 Récapitulatif de l'Architecture

- 🏠 **Réseau 1** : 192.168.1.6/24 (Passerelle: 192.168.1.1)
- 🏢 **Réseau 2** : 192.168.2.1/24 (Passerelle: 192.168.2.1)
- 🔗 **Liaison série** : 10.10.0.1/30 (10.10.0.1 ↔ 10.10.0.2)
- 🛡️ **2 Routeurs** avec interfaces Fa0/0 et Se2/0
- 🔀 **2 Switches** pour la connectivité locale
- 🖥️ **8+ équipements** terminaux au total
- ⚡ **Routage statique** pour la communication inter-réseaux

---


![image](./screenshots/Ex7.png)
# 🧪 Exercice 8: Configuration Réseau 3 Routeurs 

## 📋 Vue d'ensemble du projet

Ce projet consiste à configurer un réseau de 3 routeurs interconnectés avec des sous-réseaux locaux, permettant la communication entre tous les PC des différents réseaux.

## 🏗️ Architecture du réseau

```
                          🌟 TOPOLOGIE RÉSEAU COMPLÈTE 🌟
                        ═══════════════════════════════════

┌─────────────┐                 ┌─────────────┐                 ┌─────────────┐
│  🔷 R1 🔷   │◄────────────────┤  🔷 R2 🔷   ├────────────────►│  🔷 R3 🔷   │
│             │   📡 Série      │             │   📡 Série      │             │
│ Fa0/0:      │    10.10.0.0/30 │ Se2/0  Se3/0│    10.10.2.0/30 │        Fa0/0│
│192.168.1.193│                 │10.10.0.2    │                 │192.168.3.161│
│             │                 │             │                 │             │
│ Se2/0:      │                 │ Fa0/0:      │                 │      Se3/0: │
│ 10.10.0.1   │                 │192.168.2.1  │                 │  10.10.2.2  │
│             │                 │             │                 │             │
│             │                 │ Se3/0:      │                 │             │
│             │                 │ 10.10.2.1   │                 │             │
└─────┬───────┘                 └─────┬───────┘                 └─────┬───────┘
      │                               │                               │
      │ 🔌 Ethernet                   │ 🔌 Ethernet                   │ 🔌 Ethernet
      ▼                               ▼                               ▼
┌─────────────┐                 ┌─────────────┐                 ┌─────────────┐
│ ⚡ SWITCH 1 │                 │ ⚡ SWITCH 2 │                 │ ⚡ SWITCH 3 │
│             │                 │             │                 │             │
└─────┬───────┘                 └─────┬───────┘                 └─────┬───────┘
      │                               │                               │
      │ 🔌 Câbles droits               │ 🔌 Câbles droits               │ 🔌 Câbles droits
      ▼                               ▼                               ▼
    📍 RÉSEAU 1                       📍 RÉSEAU 2                       📍 RÉSEAU 3
  192.168.1.0/24                    192.168.2.0/24                    192.168.3.0/24
┌─────────────┐                 ┌─────────────┐                 ┌─────────────┐
│  🖥️ PC1     │                 │  💻 Laptop  │                 │  🖥️ PC9    │
│192.168.1.194│                 │192.168.2.2  │                 │192.168.3.162│
├─────────────┤                 ├─────────────┤                 ├─────────────┤
│  🖥️ PC2     │                 │  🖥️ PC6    │                 │  🖥️ PC10   │
│192.168.1.195│                 │192.168.2.3  │                 │192.168.3.163│
├─────────────┤                 ├─────────────┤                 ├─────────────┤
│  🖥️ PC3     │                 │  🖥️ PC7    │                 │  🖥️ PC11   │
│192.168.1.196│                 │192.168.2.4  │                 │192.168.3.164│
├─────────────┤                 ├─────────────┤                 └─────────────┘
│  🖥️ PC4     │                 │  🖥️ PC8    │                 
│192.168.1.197│                 │192.168.2.5  │                 
├─────────────┤                 └─────────────┘                 
│  🖥️ PC5     │                                                 
│192.168.1.198│                                                 
└─────────────┘                                                 

                        🚪 PASSERELLES PAR DÉFAUT 🚪
                        ═══════════════════════════
            192.168.1.193                192.168.2.1                 192.168.3.161
```

## ⚙️ Configuration détaillée

### 1. 🔷 Configuration des routeurs

#### 🔷 R1 (Routeur 1)
```cisco
Router> enable
Router# configure terminal
Router(config)# hostname R1

# 📡 Interface vers R2 (WAN)
R1(config)# interface serial2/0
R1(config-if)# ip address 10.10.0.1 255.255.255.252
R1(config-if)# clock rate 64000
R1(config-if)# no shutdown
R1(config-if)# exit

# 🔌 Interface LAN
R1(config)# interface fastethernet0/0
R1(config-if)# ip address 192.168.1.193 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit

# 🛤️ Routes statiques
R1(config)# ip route 192.168.2.0 255.255.255.0 10.10.0.2
R1(config)# ip route 192.168.3.0 255.255.255.0 10.10.0.2
R1(config)# ip route 10.10.2.0 255.255.255.252 10.10.0.2
```

#### 🔷 R2 (Routeur 2)
```cisco
Router> enable
Router# configure terminal
Router(config)# hostname R2

# 📡 Interface vers R1
R2(config)# interface serial2/0
R2(config-if)# ip address 10.10.0.2 255.255.255.252
R2(config-if)# no shutdown
R2(config-if)# exit

# 📡 Interface vers R3
R2(config)# interface serial3/0
R2(config-if)# ip address 10.10.2.1 255.255.255.252
R2(config-if)# clock rate 64000
R2(config-if)# no shutdown
R2(config-if)# exit

# 🔌 Interface LAN
R2(config)# interface fastethernet0/0
R2(config-if)# ip address 192.168.2.1 255.255.255.0
R2(config-if)# no shutdown
R2(config-if)# exit

# 🛤️ Routes statiques
R2(config)# ip route 192.168.1.0 255.255.255.0 10.10.0.1
R2(config)# ip route 192.168.3.0 255.255.255.0 10.10.2.2
```

#### 🔷 R3 (Routeur 3)
```cisco
Router> enable
Router# configure terminal
Router(config)# hostname R3

# 📡 Interface vers R2
R3(config)# interface serial3/0
R3(config-if)# ip address 10.10.2.2 255.255.255.252
R3(config-if)# no shutdown
R3(config-if)# exit

# 🔌 Interface LAN
R3(config)# interface fastethernet0/0
R3(config-if)# ip address 192.168.3.161 255.255.255.0
R3(config-if)# no shutdown
R3(config-if)# exit

# 🛤️ Routes statiques
R3(config)# ip route 192.168.1.0 255.255.255.0 10.10.2.1
R3(config)# ip route 192.168.2.0 255.255.255.0 10.10.2.1
R3(config)# ip route 10.10.0.0 255.255.255.252 10.10.2.1
```

### 2. 🖥️ Configuration des PC

#### 📍 Réseau 1 (PC1 à PC5)
- **🏷️ IP** : 192.168.1.194 à 192.168.1.198
- **🎭 Masque** : 255.255.255.0
- **🚪 Passerelle** : 192.168.1.193

#### 📍 Réseau 2 (Laptop + PC6 à PC8)
- **🏷️ IP** : 192.168.2.2 à 192.168.2.5
- **🎭 Masque** : 255.255.255.0
- **🚪 Passerelle** : 192.168.2.1

#### 📍 Réseau 3 (PC9 à PC11)
- **🏷️ IP** : 192.168.3.162 à 192.168.3.164
- **🎭 Masque** : 255.255.255.0
- **🚪 Passerelle** : 192.168.3.161

### 3. 📊 Adressage IP récapitulatif

| 🏷️ Équipement | 🔌 Interface | 🌐 Adresse IP | 🎭 Masque | 📍 Réseau |
|------------|-----------|------------|---------|---------|
| 🔷 R1 | Se2/0 | 10.10.0.1 | /30 | 📡 Liaison R1-R2 |
| 🔷 R1 | Fa0/0 | 192.168.1.193 | /24 | 🏠 LAN 1 |
| 🔷 R2 | Se2/0 | 10.10.0.2 | /30 | 📡 Liaison R1-R2 |
| 🔷 R2 | Se3/0 | 10.10.2.1 | /30 | 📡 Liaison R2-R3 |
| 🔷 R2 | Fa0/0 | 192.168.2.1 | /24 | 🏠 LAN 2 |
| 🔷 R3 | Se3/0 | 10.10.2.2 | /30 | 📡 Liaison R2-R3 |
| 🔷 R3 | Fa0/0 | 192.168.3.161 | /24 | 🏠 LAN 3 |

## 🚨 Problèmes rencontrés et solutions

### ❌ Problème 1 : Les routeurs ne communiquent pas entre eux
**🔍 Symptôme** : `ping` entre routeurs échoue  
**🔧 Causes possibles** :
- Interfaces non activées (`shutdown`)
- `clock rate` non configuré sur les interfaces DCE
- Mauvaise configuration IP

**✅ Solution** :
```cisco
R1(config-if)# no shutdown
R1(config-if)# clock rate 64000  # sur l'interface DCE
```

### ❌ Problème 2 : PC ne peut pas pinger sa passerelle
**🔍 Symptôme** : `PC1 ping 192.168.1.193` échoue  
**🔧 Causes possibles** :
- Interface LAN du routeur non configurée
- Mauvaise configuration IP du PC
- Problème de câblage

**✅ Solution** :
1. ✔️ Vérifier la configuration de l'interface LAN du routeur
2. ✔️ Vérifier la passerelle par défaut du PC
3. ✔️ Vérifier les câbles (droits entre PC-Switch et Switch-Routeur)

### ❌ Problème 3 : Communication inter-réseaux impossible
**🔍 Symptôme** : 
```
C:\>ping 192.168.3.164
Reply from 192.168.1.193: Destination host unreachable.
```

**🔧 Cause** : Routes statiques manquantes sur les routeurs

**✅ Solution** : Configurer les routes statiques sur tous les routeurs pour qu'ils connaissent tous les réseaux distants.

### ❌ Problème 4 : Erreur de configuration d'adressage initial
**🔍 Symptôme** : Confusion dans le plan d'adressage  
**🔧 Cause** : Utilisation non optimale des plages d'adresses

**✅ Solution** : Revoir le plan d'adressage en utilisant des réseaux /30 pour les liaisons WAN et des réseaux /24 pour les LAN.

## 🧪 Tests de validation

### 1. 🏠 Test de connectivité locale
```
PC1> ping 192.168.1.193  # PC vers sa passerelle
```

### 2. 📡 Test de connectivité inter-routeurs
```
R1# ping 10.10.0.2       # R1 vers R2
R1# ping 10.10.2.2       # R1 vers R3 (via R2)
```

### 3. 🌐 Test de connectivité inter-réseaux
```
PC1> ping 192.168.2.2    # PC1 vers PC du réseau 2
PC1> ping 192.168.3.164  # PC1 vers PC11 du réseau 3
```

## 🔍 Commandes de diagnostic utiles

```cisco
# 📋 Afficher les interfaces
show ip interface brief

# 🛤️ Afficher la table de routage
show ip route

# ⚙️ Afficher la configuration
show running-config

# 📡 Test de connectivité
ping [adresse_ip]

# 🗺️ Tracer la route
traceroute [adresse_ip]
```

## 💡 Points clés à retenir

1. **🎭 Masques de sous-réseau** : /30 pour les liaisons point-à-point, /24 pour les LAN
2. **⏰ Clock rate** : Obligatoire sur l'interface DCE des liaisons série
3. **🛤️ Routes statiques** : Nécessaires pour que chaque routeur connaisse tous les réseaux
4. **🚪 Passerelle par défaut** : Doit être configurée sur tous les PC
5. **🔌 Activation des interfaces** : `no shutdown` sur toutes les interfaces utilisées

## 🎉 Résultat final

Une fois la configuration terminée, tous les PC de tous les réseaux peuvent communiquer entre eux, démontrant une interconnexion réussie des 3 routeurs avec routage statique.

---

![image](./screenshots/Ex8.png)