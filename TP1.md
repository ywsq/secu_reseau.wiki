# Adressage réseau

* Réseau : 10.1.0.0/24

* PC1 : 10.1.0.1/24

* RED1 (attaquant) : 10.1.0.100/24

* R1 interface vers LAN : 10.1.0.254/24

* Tous ont pour passerelle par défaut : 10.1.0.254


<img width="702" height="353" alt="image" src="https://github.com/user-attachments/assets/6256df86-04b0-4799-9f4f-15c9b30b5327" />

# Configuration de base

## Routeur R1
````
conf t
 hostname R1

 interface e0/0        ! vers SW1
  ip address 10.1.0.254 255.255.255.0
  no shutdown

 interface e0/1        ! vers ext-conn-0 (Internet)
  ip address dhcp      ! si ton ext-conn fait du DHCP/NAT
  no shutdown

 ! route par défaut vers Internet
 ip route 0.0.0.0 0.0.0.0 e0/1
end
wr
````

Si le DHCP ne fonctionne pas sur e0/1, ce n’est pas grave pour l’attaque, tu peux même laisser cette interface non configurée, l’ARP poisoning fonctionnera tant que les machines ont une passerelle (10.1.0.254) à joindre.

## Switch SW1

````
conf t
 hostname SW1
 interface e0/0
  no shutdown
 interface e0/1
  no shutdown
 interface e0/2
  no shutdown
end
wr
````

Aucune config de VLAN particulière n’est nécessaire, tout peut rester en VLAN 1.

## PC1 et RED1

Dans CML, les PC sont des Linux avec l’interface ens3.

Sur PC1

````
# On nettoie l’interface
sudo ip addr flush dev ens3

# Adresse IP
sudo ip addr add 10.1.0.1/24 dev ens3
sudo ip link set ens3 up

# Passerelle par défaut
sudo ip route add default via 10.1.0.254
````

Sur RED1

````
sudo ip addr flush dev ens3
sudo ip addr add 10.1.0.100/24 dev ens3
sudo ip link set ens3 up
sudo ip route add default via 10.1.0.254
````

# Vérifier la connectivité

Sur PC1

````
ping 10.1.0.254      # vers R1
ping 10.1.0.100      # vers RED1
````
<img width="676" height="359" alt="image" src="https://github.com/user-attachments/assets/51f2a57e-d7df-4130-9549-802705988288" />


Sur RED1

````
ping 10.1.0.1        # vers PC1
ping 10.1.0.254      # vers R1
````
<img width="670" height="303" alt="image" src="https://github.com/user-attachments/assets/2947d6fe-1218-48d5-8a64-5e0c97499fb8" />

# Afficher les tables ARP

Sur PC1 et RED1, taper la commande ``ip neigh show`` ou ``arp -n``

PC1

<img width="856" height="77" alt="image" src="https://github.com/user-attachments/assets/8b02873f-64fa-4e3c-8ad1-cc557dc501a1" />

RED1

<img width="858" height="77" alt="image" src="https://github.com/user-attachments/assets/8501521f-f602-415c-b5f7-9dbb3439c55b" />


Sur R1, taper la commande ``sh ip arp``

<img width="744" height="166" alt="image" src="https://github.com/user-attachments/assets/7558fe01-7b3c-4cca-ae01-dc6226005a83" />

