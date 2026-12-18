# Batiste Ansaldi

**Réseau, VoIP et support B2B en entreprise ; homelab Proxmox à 3 hôtes avec SIEM, annuaire LDAP, sauvegardes croisées et déploiement Ansible.**

BTS SIO SISR (2e année), en alternance. Objectif : Licence Pro ASSR (administration et sécurité des systèmes et réseaux) en alternance, 2027.

## Domaines

**Réseau et VoIP**
Plus d'une centaine d'installations clients menées en autonomie : accès fibre avec secours 4G/5G, VLAN, Wi-Fi, VPN, téléphonie 3CX (2 certifications), support N1/N2.

**Systèmes et virtualisation**
Homelab de 3 hôtes Proxmox VE : LXC et VM, Proxmox Backup Server croisé, snapshots ZFS, copie hors site, annuaire LDAP central avec 2FA.

**Sécurité et automatisation**
pfSense, Wazuh, Suricata, moindre privilège. Mises à jour et déploiements par Ansible, supervision Prometheus et Grafana. Tout est documenté : procédures, décisions d'architecture, retours d'incident.

## Projets

| Projet | Contenu |
|---|---|
| [homelab-maintenance-ansible](https://github.com/batiste-ansaldi/homelab-maintenance-ansible) | Mises à jour d'un homelab Proxmox avec Ansible : snapshot avant chaque mise à jour, mode simulation, rapports en lecture seule sur les sauvegardes et ZFS. CI : ansible-lint, yamllint, gitleaks. |

## Liens

[Portfolio](https://portfolio.net-flow.fr) · [LinkedIn](https://www.linkedin.com/in/batiste-ansaldi-b63279333/)
