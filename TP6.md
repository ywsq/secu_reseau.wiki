# Configuration de base

<img width="684" height="275" alt="image" src="https://github.com/user-attachments/assets/82de26ee-3178-44c5-af89-c61cb342a819" />


R1
````
enable
conf t
! Interface vers le LAN
interface GigabitEthernet0/0
 ip address 10.1.0.254 255.255.255.0
 ip nat inside
 no shutdown
! Interface vers Internet (NAT Cloud)
interface GigabitEthernet0/1
 ip address dhcp
 ip nat outside
 no shutdown
! DHCP et NAT
ip dhcp pool LAN
 network 10.1.0.0 255.255.255.0
 default-router 10.1.0.254
 dns-server 8.8.8.8
access-list 1 permit 10.1.0.0 0.0.0.255
ip nat inside source list 1 interface GigabitEthernet0/1 overload
end
````

SW1 et SW2

````
enable
conf t
! Désactiver le routage (si image L3)
no ip routing
! Interfaces vers l'attaquant et le routeur/client
interface range g0/0-3
 switchport mode access
 no shutdown
end
````

Préparation de RED-01

````
# 1. Installer les outils (si pas installés)
apt update && apt install bridge-utils yersinia

# 2. Créer le pont (Bridge) - Question 3 de l'image
brctl addbr br0             # Créer l'interface virtuelle br0
brctl addif br0 eth0        # Ajouter l'interface vers SW-01
brctl addif br0 eth1        # Ajouter l'interface vers SW-02

# 3. Nettoyer les IPs des interfaces physiques (elles ne doivent pas avoir d'IP)
ip addr flush dev eth0
ip addr flush dev eth1

# 4. Activer le pont et les interfaces
ip link set dev eth0 up
ip link set dev eth1 up
ip link set dev br0 up

# 5. Donner une IP au pont (pour communiquer avec le réseau)
# Attention: L'image dit 10.10.1.11 mais votre topologie est en 10.1.0.0/24
ip addr add 10.1.0.11/24 dev br0

# 6. Ajouter la route par défaut (Question 4)
ip route add default via 10.1.0.254
````

# Que pouvez-vous déduire de la commande show spanning-tree sur SW-01 et SW-02 ?
Avant l'attaque : L'un des deux switchs (celui avec l'adresse MAC la plus basse) sera élu Root Bridge. Le lien direct entre SW-01 et SW-02 sera probablement en état "Forwarding". Le lien passant par votre Kali (si connecté) sera bloqué par STP pour éviter une boucle.

# Connectez RED-01 et Créez l'interface (br0)
Action réalisée dans la configuration ci-dessus. Cela transforme votre machine Linux en un "Switch transparent".

# Ajoutez une route par défaut
Commande : ip route add default via 10.1.0.254. Cela permet à RED-01 d'aller sur Internet.

# Vérifiez la connectivité
Un ping 8.8.8.8 depuis RED-01 doit fonctionner.

# En utilisant Yersinia (mode STP), réclamez le rôle ROOT
Action : Lancez yersinia -G (graphique) ou -I (interactif). Choisissez STP. Lancez l'attaque "Claiming Root Role".

Ce qui se passe : Yersinia envoie des paquets BPDU (Bridge Protocol Data Units) annonçant une priorité très basse (ex: 0).

# Capturez le trafic
Dans Wireshark, vous verrez des trames STP provenant de l'adresse MAC de RED-01 avec Root Identifier et Bridge Identifier très bas.

# Que déduire de la capture et du show spanning-tree ? Quels VLANs sont impactés ?

* Les switchs SW-01 et SW-02 croient maintenant que RED-01 est le meilleur switch (Root Bridge).

* La topologie STP change : pour aller d'un switch à l'autre, ou vers Internet, le trafic va transiter par le "Root Bridge", c'est-à-dire par votre machine RED-01.

* Vous êtes en position de Man-in-the-Middle (MitM).

* VLANs : Si le switch utilise PVST+ (Cisco par défaut), l'attaque impacte le VLAN 1 (par défaut) ou le VLAN spécifique ciblé par Yersinia.

# Quelles sont les limitations de cette technique ?

* Il faut un accès physique (ou réseau L2 direct) à deux ports de switchs ou être inséré entre deux équipements.

* Lors de l'élection du nouveau Root, le réseau subit une coupure temporaire (reconvergence STP) d'environ 30 à 50 secondes, ce qui peut alerter les administrateurs.

* Si BPDU Guard est activé, le port se coupera immédiatement.

# Quel type d'attaque est réalisé ici ?
C'est une attaque STP Root Bridge Hijacking (Détournement de racine STP), permettant un Man-in-the-Middle (MitM) au niveau de la couche 2.

# Comment se protéger ?
Il existe deux commandes principales à mettre sur les switchs Cisco :

Root Guard : Empêche un port de devenir un "Root port" (à mettre sur les ports vers les appareils qui ne devraient jamais être switch racine).

````
SW-01(config-if)# spanning-tree guard root
````

BPDU Guard : Désactive le port si un paquet BPDU (paquet de switch) est reçu. À mettre impérativement sur les ports utilisateurs (Access ports).

````
SW-01(config-if)# spanning-tree bpduguard enable
````