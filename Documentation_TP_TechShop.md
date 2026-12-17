# TP TechShop — Infrastructure Réseau Multi-VLAN & Linux

**Contexte :** BTS SIO option SISR — Réalisation professionnelle (Épreuve E5)  
**Environnement :** VirtualBox, machines virtuelles Linux, architecture multi-VLAN

## Synthèse du projet
Mise en place et validation d'une maquette d'infrastructure réseau pour **TechShop** reposant sur une segmentation multi-VLAN, du routage inter-VLAN, un service DHCP et des règles de sécurité pour cloisonner les échanges.

## Objectifs & Périmètre technique
* **Segmentation réseau :** séparation des flux via plusieurs VLANs dédiés aux différents rôles/zones.
* **Routage inter-VLAN :** mise en place du routage entre les sous-réseaux pour contrôler la communication entre zones.
* **Services réseau :** configuration d'un service DHCP pour l'adressage automatique et tests de connectivité.
* **Sécurisation :** filtrage et contrôle des accès entre les VLANs selon le principe du moindre privilège.

## Architecture & Livrables documentés
* Schéma logique et physique de la topologie sous VirtualBox.
* Plan d'adressage IPv4 (sous-réseaux, masques, passerelles, plages DHCP).
* Preuves de validation : tests `ping`, tables de routage et vérifications d'accès.

## Compétences mobilisées
`VirtualBox` • `Linux` • `Multi-VLAN` • `Routage inter-VLAN` • `DHCP` • `Sécurité réseau`