# Configuration de base

<img width="842" height="472" alt="image" src="https://github.com/user-attachments/assets/fc7ca484-edef-4719-9c15-faaf0dce76e4" />


R1 (DHCP légitime)
````
conf t
 hostname R1
 interface e0/0
  ip address 10.1.0.254 255.255.255.0
  no shut
!
ip dhcp excluded-address 10.1.0.1 10.1.0.50
ip dhcp excluded-address 10.1.0.100 10.1.0.254
ip dhcp pool FORMATION
 network 10.1.0.0 255.255.255.0
 default-router 10.1.0.254
 dns-server 8.8.8.8
 lease 0 5
end
wr
````

ROGUE-01 (DHCP pirate)
````
conf t
 interface e0/0
  ip address 10.1.0.253 255.255.255.0
  no shut
!
no service dhcp                         ! off au départ
ip dhcp pool ROGUE
 network 10.1.0.0 255.255.255.0
 default-router 10.1.0.100              ! passerelle = RED-01 (MITM)
 dns-server 8.8.8.8
 lease 0 5
end
wr
````

# DHCP Snooping sur SW1

Sur SW1:
````
conf t
 ip dhcp snooping
 no ip dhcp snooping information option     ! (voir explication plus bas)
 ip dhcp snooping vlan 1

 interface e3/3          ! vers RT-01 (serveur légitime)
  ip dhcp snooping trust

 interface e0/1          ! IT-01 - port non fiable
  ip dhcp snooping limit rate 100

 interface e0/2          ! RED-01 - port non fiable
  ip dhcp snooping limit rate 50

 interface e0/3          ! ROGUE-01 - port non fiable (très important)
  ip dhcp snooping limit rate 10
end
wr
````

Commandes pour vérifier:
````
show ip dhcp snooping
show ip dhcp snooping binding
````

<img width="712" height="303" alt="image" src="https://github.com/user-attachments/assets/20f9d108-723f-4f90-9457-c796ca5e377e" />


# Le service DHCP de ROGUE-01 est-il actif ?

Il peut l’être mais cela n’a plus d’effet : les DHCPOFFER/ACK venant d’un port non-trusted sont jetés par le switch.
````
ROGUE-01# conf t
ROGUE-01(config)# service dhcp
ROGUE-01(config)# end
ROGUE-01# show ip dhcp binding
````

# Pourquoi les clients n’utilisent-ils plus ce DHCP ?

Parce que DHCP Snooping autorise seuls les messages serveur reçus sur des ports "trusted". Ici, E3/3 (R1) est trusted, E0/3 (ROGUE-01) ne l’est pas, donc ses offres sont bloquées au niveau L2.

# Libérer les baux sur R1 (utile après tests)
````
RT-01# clear ip dhcp binding *
RT-01# show ip dhcp binding
````

<img width="974" height="144" alt="image" src="https://github.com/user-attachments/assets/a484f4b8-9ba8-48a2-a246-839a89ea51e4" />

Je relance un bail sur PC1:
````
sudo ip addr flush dev ens3
sudo netplan apply
ip addr show dev ens3
ip route
````

# Comment fonctionne la protection ?

Le switch surveille les paquets DHCP DISCOVER/REQUEST depuis les ports non-trusted, mais n’autorise les réponses serveur (OFFER/ACK/NAK) que depuis les ports trusted. Il construit simultanément une binding table (IP - MAC - VLAN - port).

# Rôle de no ip dhcp snooping information option

Cette commande désactive l’insertion de l’option 82 (circuit-id/remote-id) par le switch. Certains serveurs DHCP "simples" refusent ou ignorent les paquets contenant cette option. on la retire pour éviter des interactions indésirables.

# Rôle de ip dhcp snooping limit rate ?

On limite le débit de requêtes DHCP par port d’accès afin de mitiger les floods/starvation (ex. Yersinia). Au-delà du seuil, les paquets sont dropés et un compteur est incrémenté.

# Analyser show ip dhcp snooping et show ip dhcp snooping binding vlan 1

* Le premier affiche l’état global, les ports trusted, les counters de drops.

* Le second liste les bindings valides (IP, MAC, VLAN, interface) appris via DHCP.

# Limites de DHCP Snooping

La protection agit au moment du bail DHCP. Un hôte en IP statique contourne la partie "choix du serveur", d’où l’intérêt de coupler avec DAI ou IP Source Guard.

# DAI sur SW1

Le but est d’empêcher ARP spoofing en vérifiant les couples IP et MAC d’après la binding table de DHCP Snooping.

Sur SW1:
````
conf t
 ip arp inspection vlan 1
 interface e3/3                       ! uplink vers RT-01
  ip arp inspection trust             ! confiance seulement côté réseau
end
wr
````

Tous les ports d’accès restent non-trusted par défaut : leurs paquets ARP sont inspectés, et dropés s’ils ne correspondent pas à un binding DHCP valide.

# Rôle de chaque ligne

* ip arp inspection vlan 1 : active DAI sur le VLAN 1.

* ip arp inspection trust sur e3/3 : exempte l’uplink de l’inspection (trafic ARP "réseau").

# Désactiver/réactiver l’interface liée à RED1 (ex. e0/2)
````
conf t
 interface g0/2
  shutdown
  no shutdown
end
````

Vérifier la connectivité de RED1

Avec une IP statique 10.1.0.100/24, ses ARP risquent d’être dropés (car pas de binding DHCP), donc pings/accès échouent sur le switch :
````
show ip arp inspection statistics
show ip arp inspection interfaces
````