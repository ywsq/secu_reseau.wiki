# Configuration des Appareils

1. Configuration du Routeur R1
Ce routeur doit agir comme passerelle, serveur DHCP et effectuer le NAT pour l'accès Internet.

````
! Accéder au mode configuration
enable
configure terminal

! 1. Configurer l'interface LAN (interne)
interface GigabitEthernet0/0
 description Link to SW-01
 ip address 10.1.0.254 255.255.255.0
 ip nat inside
 no shutdown
 exit

! 2. Configurer l'interface WAN (vers Internet)
! En CML, le nœud "External Connector" ou "NAT" donne souvent une IP via DHCP
interface GigabitEthernet0/3
 description Link to INTERNET
 ip address dhcp
 ip nat outside
 no shutdown
 exit

! 3. Configurer le serveur DHCP (Scope 10.1.0.51-99)
ip dhcp excluded-address 10.1.0.1 10.1.0.50
ip dhcp excluded-address 10.1.0.100 10.1.0.254
ip dhcp pool LAN_POOL
 network 10.1.0.0 255.255.255.0
 default-router 10.1.0.254
 dns-server 8.8.8.8
 exit

! 4. Configurer le NAT (Pour que RED-01 accède à Internet)
access-list 1 permit 10.1.0.0 0.0.0.255
ip nat inside source list 1 interface GigabitEthernet0/3 overload
````

2. Configuration du Switch (SW-01)
Le switch a besoin d'une IP de management pour voir les effets de l'attaque plus tard (CPU, tables).

````
enable
configure terminal

! Désactiver le routage IP si activé (c'est un switch L2 ici)
no ip routing

! Configurer l'interface de management (VLAN 1 par défaut)
interface vlan 1
 ip address 10.1.0.241 255.255.255.0
 no shutdown
 exit

! Passerelle par défaut (pour répondre au ping hors du sous-réseau si besoin)
ip default-gateway 10.1.0.254

! Activer CDP globalement (c'est souvent le cas par défaut, mais on s'assure)
cdp run
````

# Vérifiez la connectivité de RED-01 vers Internet

Sur RED-01, j'ouvre un terminal et tape ping 8.8.8.8 ou ping google.com.

Le NAT et le DHCP sur R1 fonctionnent, vous devriez avoir une réponse.

# Capture Wireshark sur le lien de RED-01

Dans CML, je fais un clic droit sur le lien entre RED-01 et SW-01 > "Packet Capture".

Je filtre sur cdp. Je vois des paquets arrivant du Switch (SW-01) et du Routeur (RT-01) toutes les 60 secondes environ.

# Utilisation de Yersinia (Envoi d'un paquet CDP)

Sur RED-01 (en root) : je lance yersinia -G (interface graphique) ou yersinia -I (interactive mode). je choisis "CDP".

Je sélectionne "Claiming to be a CDP neighbor" ou j'envoie un paquet customisé.

# Que pouvez-vous déduire des informations ?

Le protocole CDP (Cisco Discovery Protocol) n'est pas chiffré. En écoutant simplement le réseau (sniffing), un attaquant récupère des informations critiques sur l'infrastructure :

* Platform : Le modèle du switch (ex: Cisco 2960, CML Switch).
* Software Version : La version de l'IOS (utile pour trouver des vulnérabilités CVE spécifiques).
* Native VLAN : Le VLAN natif (souvent le 1), utile pour des attaques de saut de VLAN (VLAN Hopping).
* IP Address : L'adresse de management du switch ($10.1.0.241$).
* Port ID : Le port sur lequel nous sommes connectés.

# Réalisez une attaque de type CDP Flooding

Dans Yersinia, je choisis l'attaque "CDP flooding". Cela va générer des milliers de paquets CDP prétendant venir de milliers de voisins (voisins virtuels) différents.

# Que déduisez-vous des commandes show processes cpu history et sh cdp neighbors ?

Je retourne sur la console de SW-01.
avec ``sh cdp neighbors`` : La table est remplie de fausses entrées. Le switch pense qu'il est connecté à des centaines d'autres appareils.

``show processes cpu`` : je vois un pic d'utilisation CPU.

Donc, le processus "CDP Input" consomme toutes les ressources du switch pour tenter de traiter ces milliers de paquets entrants. Le switch devient lent, voire inaccessible (Déni de service du plan de contrôle).

# Quelles sont les limitations de cette technique ?

L'attaque sature la table mémoire CDP du switch. Une fois la mémoire pleine, le switch peut soit planter, soit arrêter d'accepter de nouveaux voisins légitimes.
Sur les équipements modernes, il existe parfois des limites intégrées, mais cela reste efficace pour saturer le CPU.L'attaque est locale (Layer 2). L'attaquant doit être physiquement connecté ou sur le même réseau logique.

# Quel type d'attaque est réalisé ici ?

C'est une attaque par Déni de Service (DoS) ciblant le plan de contrôle (Control Plane) de l'équipement réseau via épuisement de ressources (CPU et Mémoire).

# Comment se protéger ?

 La meilleure protection est de désactiver CDP là où il n'est pas nécessaire (vers les utilisateurs finaux ou les zones non fiables).
Globalement (sur tout le switch) : 

```` 
SW-01(config)# no cdp run
````

Par interface (recommandé vers les PC/Attaquants comme e0/1 et e0/2):
````
SW-01(config)# interface range Gi0/1-2
SW-01(config-if)# no cdp enable
````
Alternative : Utiliser un protocole standard comme LLDP qui peut être configuré plus finement, ou simplement désactiver tout protocole de découverte vers les ports "Access".