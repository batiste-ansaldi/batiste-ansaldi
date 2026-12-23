# Batiste Ansaldi

**EN** · [Français](#français)

**Systems, network and telecom technician (work-study): B2B networks, VoIP and support, plus a 3-node Proxmox homelab with SIEM, central LDAP directory, cross backups and Ansible maintenance.**

BTS SIO SISR (2nd year), work-study. Next step: Licence Pro ASSR (system and network administration and security), work-study, 2027.

## What I do

**Networks and VoIP**
100+ customer installations delivered autonomously: fibre with 4G/5G failover, VLANs, Wi-Fi, VPN, 3CX telephony (2 certifications), L1/L2 support.

**Systems and virtualization**
3-node Proxmox VE homelab: LXC and VMs, cross-replicated Proxmox Backup Server, ZFS snapshots, off-site copy, central LDAP directory with 2FA.

**Security and automation**
pfSense, Wazuh, Suricata, least privilege. Updates and deployments with Ansible, monitoring with Prometheus and Grafana. Everything is documented: procedures, architecture decisions, incident reviews.

## Projects

| Project | What it is |
|---|---|
| [homelab-maintenance-ansible](https://github.com/batiste-ansaldi/homelab-maintenance-ansible) | Safe updates for a Proxmox homelab with Ansible: snapshot before every update, dry-run mode, read-only reports on backups and ZFS. CI: ansible-lint, yamllint, gitleaks. |
| [infra-opsec](https://github.com/batiste-ansaldi/infra-opsec) | Detects infrastructure leaks (private IPs, hostnames, internal domains, personal paths) in a git repository **and its whole history** before publishing; complements secret scanners such as gitleaks. Python, standard library only, 230 tests, CI on Python 3.11–3.13. |
| [homelab-alerting-as-code](https://github.com/batiste-ansaldi/homelab-alerting-as-code) | Prometheus alert rules for a Proxmox homelab, with a unit test for every rule, a tested Alertmanager routing and deliberate-breakage checks (90 of 90 caught). The same scripts run locally and in CI. |

## Links

[Portfolio](https://portfolio.net-flow.fr) · [LinkedIn](https://www.linkedin.com/in/batiste-ansaldi)

---

## Français

**Technicien systèmes, réseaux et télécoms en alternance : réseau, VoIP et support B2B, et un homelab Proxmox à 3 hôtes avec SIEM, annuaire LDAP central, sauvegardes croisées et maintenance par Ansible.**

BTS SIO SISR (2e année), en alternance. Objectif : Licence Pro ASSR (administration et sécurité des systèmes et réseaux) en alternance, 2027.

### Ce que je fais

**Réseau et VoIP**
Plus de 100 installations clients menées en autonomie : fibre avec secours 4G/5G, VLAN, Wi-Fi, VPN, téléphonie 3CX (2 certifications), support N1/N2.

**Systèmes et virtualisation**
Homelab de 3 hôtes Proxmox VE : LXC et VM, Proxmox Backup Server en réplication croisée, snapshots ZFS, copie hors site, annuaire LDAP central avec 2FA.

**Sécurité et automatisation**
pfSense, Wazuh, Suricata, moindre privilège. Mises à jour et déploiements par Ansible, supervision Prometheus et Grafana. Tout est documenté : procédures, décisions d'architecture, retours d'incident.

### Projets

| Projet | Contenu |
|---|---|
| [homelab-maintenance-ansible](https://github.com/batiste-ansaldi/homelab-maintenance-ansible) | Mises à jour sûres d'un homelab Proxmox avec Ansible : snapshot avant chaque mise à jour, mode simulation, rapports en lecture seule sur les sauvegardes et ZFS. CI : ansible-lint, yamllint, gitleaks. |
| [infra-opsec](https://github.com/batiste-ansaldi/infra-opsec) | Détecte les fuites d'infrastructure (IP privées, noms de machines, domaines internes, chemins personnels) dans un dépôt git **et tout son historique** avant publication ; complète les scanners de secrets comme gitleaks. Python sans dépendance, 230 tests, CI sur Python 3.11 à 3.13. |
| [homelab-alerting-as-code](https://github.com/batiste-ansaldi/homelab-alerting-as-code) | Règles d'alerte Prometheus pour un homelab Proxmox : un test unitaire par règle, un routage Alertmanager testé et des défauts introduits volontairement pour prouver que les tests savent échouer (90 sur 90 détectés). Les mêmes scripts en local et en CI. |

### Liens

[Portfolio](https://portfolio.net-flow.fr) · [LinkedIn](https://www.linkedin.com/in/batiste-ansaldi)
````

Le lien LinkedIn ne fonctionnera que si l'URL `linkedin.com/in/batiste-ansaldi` est bien active sur ton profil. Teste-la dans un navigateur avant de publier.
