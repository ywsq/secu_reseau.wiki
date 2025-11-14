# Configuration de base

<img width="842" height="472" alt="image" src="https://github.com/user-attachments/assets/fc7ca484-edef-4719-9c15-faaf0dce76e4" />


RT-01 (DHCP légitime)
````
conf t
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
 interface f0/0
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

 interface g3/3          ! vers RT-01 (serveur légitime)
  ip dhcp snooping trust

 interface g0/1          ! IT-01 - port non fiable
  ip dhcp snooping limit rate 100

 interface g0/2          ! RED-01 - port non fiable
  ip dhcp snooping limit rate 50

 interface g0/3          ! ROGUE-01 - port non fiable (très important)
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