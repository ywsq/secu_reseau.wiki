# Configuration Réseau

R1

````
conf t
! Interfaces
int e0/0
 ip address 10.1.0.254 255.255.255.0
 no shut
!
int e0/1
 ip address dhcp
 no shut
!
! Routage par défaut vers "Internet"
ip route 0.0.0.0 0.0.0.0 dhcp
!
! DHCP légitime (réserve 51-99)
ip dhcp excluded-address 10.1.0.1 10.1.0.50
ip dhcp excluded-address 10.1.0.100 10.1.0.254
ip dhcp pool LAN10
 network 10.1.0.0 255.255.255.0
 default-router 10.1.0.254
 dns-server 8.8.8.8
 domain-name formation.lab
end
wr
````

Vérification
````
show ip int br
show ip dhcp binding
show ip dhcp pool
````
# Réponses aux questions

Connectivité de RED-01 : ping vers 10.1.0.254

Réservations DHCP en cours : show ip dhcp binding sur R1 liste les baux actifs (IP, MAC, interface).

Yersinia, attaque DHCP Starvation : envois massifs de DHCPDISCOVER avec MAC aléatoires pour saturer la pool 51–99 du serveur légitime.

CPU et Wireshark : pic CPU sur RT-01 (process DHCP) et rafale de trames DISCOVER/OFFER, on observe une cadence anormale et des adresses chaddr (MAC) changeantes.

Type de requête : principalement DHCPDISCOVER (et parfois REQUEST), car c’est le message qui initie l’allocation et permet d’épuiser les baux.

Différence entre paquet légitime et faux : adresse MAC source/chaddr aléatoire (OUI variés), séquence/transaction-ID atypiques et absence d’Option 82 (relay). Le timing et la fréquence sont aussi non humains.

Type d’attaque : DoS contre le service DHCP (épuisement de la plage d’adresses).

Redémarrer IT-01 : n’obtient plus d’IP du serveur légitime si la pool est saturée (pas d’adresse, ou très long délai).

Comment se protéger (contre la starvation) : DHCP Snooping sur SW1 avec port "trusted" côté R1 et rate-limit DHCP sur ports d’accès. Port-Security (limiter le nombre de MAC), Storm-Control, segmentation VLAN, 802.1X.

Plusieurs serveurs DHCP sur un même sous-réseau : le client prend le premier OFFER reçu donc la latence/position de l’attaquant détermine souvent le gagnant.

Vérifie ROGUE-01 : il sert 10.1.0.101–150 avec default-router 10.1.0.100 (RED-01).

Démarrer ROGUE-01 : fait.

Redémarre IT-01, accès Internet ? Au départ non, car la passerelle 10.1.0.100 (RED-01) ne routait pas, après activation de l’IP forwarding + route par défaut, oui, mais via l’attaquant.

IP forwarding sur RED-01 + capture : l’attaquant devient une passerelle L3 dans le même VLAN (un one-armed router) et voit tout le trafic d’IT-01 vers Internet.

Utilité des options Yersinia (DHCP) :

sending DISCOVER packet : starvation (épuiser les baux).

creating DHCP rogue server : serveur pirate distribuant une passerelle/DNS malveillante.

sending RELEASE packet : libérer des baux (perturber ou recycler).

sending RAW packet : paquets DHCP artisanaux (tests/évasion).

Capture du trafic d’IT-01 depuis RED-01 : avec tcpdump/Wireshark, on observe SYN/ACK, HTTP/ICMP, etc., preuve du MITM par DHCP.

Limitations de la technique : inefficace si DHCP Snooping + ports trusted uniquement côté vrai serveur. Port-Security limite MAC spoofing, la portée est locale au VLAN, facilement détectable (pics DHCP, logs).

Type d’attaque ici : enchaînement DHCP spoofing -> détournement de passerelle -> Man-in-the-Middle (MITM), précédé d’un DoS DHCP (starvation).

Protection globale : activer DHCP Snooping, IP Source Guard et Dynamic ARP Inspection sur SW1, marquer comme trusted uniquement le port vers RT-01, limiter le taux de paquets DHCP/ARP, appliquer Port-Security, authentifier les ports avec 802.1X, et segmenter les VLANs.