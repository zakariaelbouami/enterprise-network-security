# Enterprise Network Design & Security

Conception et sécurisation de l'infrastructure réseau d'une entreprise avec **Cisco Packet Tracer** : segmentation en VLAN, routage inter-VLAN, DHCP, ACL et durcissement des équipements.

> Projet de laboratoire réalisé en simulation. Les identifiants et les empreintes de mots de passe ont été retirés des fichiers de configuration publiés.

## Contexte

Une entreprise de quatre départements (Administration, Informatique, Ressources humaines, Direction) a tous ses postes sur un même réseau plat : aucune segmentation et aucun contrôle des échanges.

**Mission** : concevoir et sécuriser toute l'infrastructure pour isoler les départements, n'autoriser que les flux nécessaires et protéger l'administration des équipements.

## Architecture

```
            Internet (simulation)
                    |
          R1-GW (Cisco 2911)
     routage inter-VLAN + ACL + DHCP
                    | Gi0/0 (sous-interfaces 802.1Q)
                    | trunk
          SW-CORE (Cisco 2960)
   VLAN 10 · 20 · 30 · 40 · 99 · 999
     |         |        |        |
   Admin   Informatique  RH   Direction  (+ serveur d'application)
```

![Topologie](screenshots/01-topologie.png)

Technologies : VLAN et 802.1Q, IPv4 et subnetting, router-on-a-stick, DHCP, ACL étendues, port security, SSH v2.

## Plan d'adressage

| VLAN | Nom | Réseau | Passerelle |
|---|---|---|---|
| 10 | ADMINISTRATION | 192.168.10.0/24 | 192.168.10.1 |
| 20 | INFORMATIQUE | 192.168.20.0/24 | 192.168.20.1 |
| 30 | RH | 192.168.30.0/24 | 192.168.30.1 |
| 40 | DIRECTION | 192.168.40.0/24 | 192.168.40.1 |
| 99 | MANAGEMENT | 192.168.99.0/24 | 192.168.99.1 (R1-GW) · 192.168.99.2 (SW-CORE) |
| 999 | BLACKHOLE | aucun | ports inutilisés |

Le serveur d'application a l'adresse fixe **192.168.20.5** (VLAN 20). Les postes reçoivent leur adresse par DHCP, la plage `.1` à `.9` de chaque réseau étant réservée.

## Affectation des ports du switch

| Ports | VLAN | Usage |
|---|---|---|
| Fa0/2 – Fa0/3 | 10 | Postes Administration |
| Fa0/4 – Fa0/5 | 20 | Postes Informatique |
| Fa0/6 – Fa0/7 | 30 | Postes RH |
| Fa0/8 – Fa0/9 | 40 | Postes Direction |
| Fa0/10 | 20 | Serveur d'application |
| Gi0/1 | trunk | Lien vers R1-GW (VLAN natif 99) |
| Fa0/1, Fa0/11 – Fa0/24, Gi0/2 | 999 | Inutilisés, éteints |

## Réalisation

### 1. VLAN et trunk

Création des VLAN, affectation des ports en mode access et trunk 802.1Q vers le routeur.

![show vlan brief](screenshots/02-vlan-brief.png)
![show interfaces trunk](screenshots/03-trunk.png)

### 2. Routage inter-VLAN (router-on-a-stick)

Une sous-interface par VLAN sur `Gi0/0` du routeur, chacune avec `encapsulation dot1Q <vlan>` et l'adresse de passerelle du département.

![show ip interface brief](screenshots/04-routeur-interfaces.png)

### 3. DHCP

Un pool par VLAN sur R1-GW, avec passerelle et DNS, et adresses `.1` à `.9` exclues.

![Baux DHCP](screenshots/05-dhcp-binding.png)
![Configuration reçue par un poste](screenshots/09-ipconfig-dhcp.png)

### 4. Contrôle des flux par ACL

Politique en **liste blanche** : une ACL étendue nommée par VLAN, appliquée en entrée de chaque sous-interface, au plus près de la source.

| Source ↓ / Destination → | Administration | Informatique | RH | Direction |
|---|---|---|---|---|
| **Administration** | - | Serveur seulement | ✗ | ✗ |
| **Informatique** | ✓ | - | ✓ | ✓ |
| **RH** | ✗ | Serveur seulement | - | ✗ |
| **Direction** | ✓ | Serveur seulement | ✓ | - |

Chaque ACL commence par deux règles indispensables : l'autorisation du DHCP (`udp bootpc → bootps`) et celle des réponses ICMP (`echo-reply`), car les réponses traversent aussi une ACL en entrée.

![Flux autorisé](screenshots/06-ping-autorise.png)
![Flux bloqué](screenshots/07-ping-bloque.png)
![Compteurs des ACL](screenshots/08-access-lists.png)

### 5. Durcissement

| Mesure | Objectif |
|---|---|
| VLAN 99 dédié au management | Isoler l'administration des équipements |
| VLAN natif 99 et VLAN autorisés restreints sur le trunk | Limiter les VLAN transportés et éviter le trafic non étiqueté sur le VLAN 1 |
| Ports inutilisés éteints, dans un VLAN sans usage (999) | Empêcher le branchement d'un équipement non autorisé |
| Port security (1 adresse MAC, mode sticky, violation `restrict`) | Limiter chaque port à l'équipement attendu |
| SSH v2 seul (Telnet désactivé), `login local`, clés RSA 2048 bits | Chiffrer l'administration à distance |
| Mots de passe chiffrés, bannière d'avertissement | Bonnes pratiques de base |
| Interface VLAN 1 désactivée | Ne pas utiliser le VLAN par défaut pour la gestion |

L'accès au réseau de management n'est autorisé qu'au département Informatique : l'ACL du VLAN 10 le bloque pour l'Administration.

![Trunk durci](screenshots/10-trunk-durci.png)
![VLAN 99 et 999](screenshots/11-vlan-99-999.png)
![Ports éteints](screenshots/12-ports-disabled.png)
![Port security](screenshots/13-port-security.png)
![SSH depuis Informatique](screenshots/14-ssh-info1-vers-routeur.png)
![SSH refusé depuis Administration](screenshots/15-ssh-admin1-refuse.png)

## Validation

| Test | Attendu | Résultat |
|---|---|---|
| Ping dans un même VLAN | ✓ | Conforme |
| Ping entre VLAN autorisés (ex. Direction → Administration) | ✓ | Conforme |
| Ping entre VLAN interdits (ex. Administration → RH) | ✗ (`Destination host unreachable`, renvoyé par la passerelle) | Conforme |
| Tous les départements → serveur | ✓ | Conforme |
| Attribution DHCP sur les 4 VLAN | Adresse, passerelle et DNS reçus | Conforme |
| SSH depuis Informatique vers R1-GW et SW-CORE | ✓ | Conforme |
| SSH depuis Administration vers le management | ✗ (timeout) | Conforme |

## Problèmes rencontrés

- **Ping impossible dans un même VLAN** : un poste n'était pas branché sur le port prévu. `show vlan brief` et `show interfaces status` ont permis de voir quel port était dans quel VLAN et de faire correspondre le câblage.
- **ACL qui bloquaient le DHCP et les réponses de ping** : l'ACL en entrée filtre aussi les réponses et les broadcasts DHCP. Il a fallu autoriser explicitement `bootps` et `echo-reply`.
- **Plage de ports du durcissement** : l'extinction des ports inutilisés devait épargner le serveur (Fa0/10), ce qui a nécessité de vérifier le câblage réel avant d'appliquer les commandes.
- **SSH désactivé** : `ip domain-name` doit être défini avant `crypto key generate rsa`, et la commande s'écrit sans l'option `modulus` dans Packet Tracer.
- **Lignes VTY non protégées** : les lignes 5 à 15 du switch n'avaient pas `transport input ssh`, ce qui laissait Telnet possible. Corrigé.

## Compétences démontrées

Conception d'architecture réseau, segmentation VLAN, adressage IPv4, routage inter-VLAN, DHCP, filtrage par ACL étendues, durcissement d'équipements Cisco (port security, SSH, isolation du management), diagnostic et documentation technique.

## Pistes d'amélioration

- DHCP snooping et Dynamic ARP Inspection
- Redondance (second switch, EtherChannel, HSRP)
- NAT et accès Internet simulé
- Journalisation centralisée (syslog) et supervision (SNMPv3)
- Authentification centralisée (AAA)

## Contenu du dépôt

```
enterprise-network-security/
├── README.md
├── enterprise-network-security.pkt   # fichier Packet Tracer
├── configs/
│   ├── sw-core.txt                   # running-config du switch (nettoyée)
│   └── r1-gw.txt                     # running-config du routeur (nettoyée)
├── screenshots/                      # preuves (01 à 15)
└── docs/
    └── matrice-des-flux.md
```

## Auteur

**Zakaria El Bouami** - Étudiant en génie informatique, spécialité réseaux et cybersécurité, École Polytechnique d'Agadir.
