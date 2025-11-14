# Configuration de base

<img width="705" height="299" alt="image" src="https://github.com/user-attachments/assets/2e13f7e3-f6e4-44ee-855c-1ce4cac410f6" />


R1
````
conf t
 hostname RT-01
 interface e0/0
  ip address 10.1.0.254 255.255.255.0
  no shut
end
wr
````

SW1
````
conf t
 hostname SW1
 interface e0/1   ! vers IT-01
  no shut
  spanning-tree portfast
 interface e0/2   ! vers RED-01
  no shut
  spanning-tree portfast
 interface e3/3   ! vers RT-01
  no shut
end
wr
````

PC1
````
sudo ip addr flush dev ens3
sudo ip addr add 10.1.0.1/24 dev ens3
sudo ip link set ens3 up
sudo ip route add default via 10.1.0.254
````

RED1
````
sudo ip addr flush dev ens3
sudo ip addr add 10.1.0.100/24 dev ens3
sudo ip link set ens3 up
sudo ip route add default via 10.1.0.254

# Outils
sudo apt update
sudo apt install -y dsniff tcpdump   # macof est dans dsniff
````

# Afficher table Mac du switch

Sur SW1: ``show mac address-table dynamic``

<img width="447" height="215" alt="image" src="https://github.com/user-attachments/assets/e0f93f3d-e025-4bb5-ab3a-1d000d1438de" />


# Lancer l'attaque

Sur RED1, j'ouvre deux terminaux:

* Terminal A, flooding : ``sudo macof -i ens3 -n 200000``

* Terminal B, capture : ``sudo tcpdump -i ens3 ip host 10.1.0.1 -n``

Sur SW1, j'observe la table MAC:

``show mac address-table dynamic`` ou ``show mac address-table count``

<img width="469" height="444" alt="image" src="https://github.com/user-attachments/assets/32b5128a-929e-445e-a62f-b99a95e2e044" />

On peut voir que le nombre d'entrée a explosé.

# Différence entre trame légitime et trame d’attaque

* Légitime : même MAC source stable sur le port, adresses IP cohérentes, cadence normale.

* Attaque macof : flux massif de trames avec MAC source différente à chaque paquet, souvent IP/MAC incohérentes, objectif de remplir la CAM pour provoquer l’unknown-unicast flooding.


# Type d’attaque réalisé

Une attaque de déni de service sur la table CAM du commutateur (souvent appelée CAM table overflow / MAC address flooding) qui conduit à un comportement de hub et permet la capture passive de trafic unicast au sein du VLAN.

# Contre-mesures

Mesure principale : ``port-security`` sur les ports d’accès, en limitant le nombre d’adresses MAC apprenables et en définissant une action en cas de dépassement.

Sur SW1, je désactive l’attaque (Ctrl+C sur RED-01), puis j'applique :

````
conf t
interface e0/2                    ! port où est RED-01 (non fiable)
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict   ! (ou shutdown)
 switchport port-security aging time 2
end
wr

show port-security interface e0/2
````

Je relance macof et je vois des violations ``port-security`` et un compte de paquets bloqués (restrict) et possiblement un port down (shutdown).

Autres mesures utiles (selon plate-forme Cisco) :

* storm-control unicast pour limiter l’unknown-unicast

* segmentation par VLAN, 802.1X / NAC pour contrôler qui se connecte

* monitoring (SNMP/syslog) des anomalies sur les ports d’accès.