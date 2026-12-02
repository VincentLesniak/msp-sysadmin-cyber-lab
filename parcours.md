# Parcours de l'étape 1, séance par séance

Pas de calendrier fixe : une séance dure environ 1 h 30 à 2 h, et on passe à la suivante quand le **point de contrôle** est validé. Coche au fur et à mesure.

Les fiches de référence : [réseau](01-reseau.md), [écosystème Microsoft](02-ecosysteme-microsoft.md), [sauvegardes](03-sauvegardes.md).

---

## Bloc A : Réseau

### Séance 1 : Adressage et sous-réseaux
- Lire : fiche réseau, section 1.
- Ressource : [IT-Connect, les bases du réseau TCP/IP, IPv4 et IPv6](https://www.it-connect.fr/cours/les-bases-du-reseau-tcpip-ipv4-et-ipv6/).
- Pratique : calcule à la main 10 sous-réseaux (/25, /26, /27, /28) : adresse réseau, broadcast, première et dernière adresse utilisables. Vérifie ensuite avec un calculateur en ligne.
- [ ] **Point de contrôle** : découper `192.168.10.0/24` en 4 sous-réseaux égaux, sans aide.

### Séance 2 : DHCP, DNS, NAT sur une vraie machine
- Lire : fiche réseau, sections 2 à 4.
- Pratique sur ton PC :
  - `ipconfig /all` (ou `ip a` sous Linux) : repère ton IP, ton masque, ta passerelle, ton DNS, ton serveur DHCP et la durée du bail ;
  - `Resolve-DnsName <un domaine> -Type MX`, puis `-Type TXT` : trouve qui héberge les mails d'une entreprise et lis son enregistrement SPF ;
  - compare ton IP locale et ton IP publique : c'est le NAT.
- [ ] **Point de contrôle** : expliquer en 5 phrases ce qui se passe entre « j'allume mon PC » et « la page s'affiche ».

### Séance 3 : Prise en main de Packet Tracer
- Installer [Cisco Packet Tracer](https://www.netacad.com/) (compte Netacad gratuit). Le cours gratuit « Getting Started with Cisco Packet Tracer » montre l'interface.
- Ressource FR : [OpenClassrooms, Simulez le schéma de votre réseau avec Cisco Packet Tracer](https://openclassrooms.com/fr/courses/7192261-simulez-le-schema-de-votre-reseau-avec-cisco-packet-tracer).
- Pratique : un switch, 3 PC en adressage fixe, un `ping` qui passe.
- [ ] **Point de contrôle** : savoir ouvrir le CLI d'un switch et afficher sa configuration (`show running-config`).

### Séance 4 : VLAN et routage inter-VLAN
- Lire : fiche réseau, section 5.
- Ressources : [IT-Connect, mise en place de VLAN et de routage inter-VLAN](https://www.it-connect.fr/mise-en-place-de-vlans-et-de-routage-inter-vlans/), et le [chapitre VLAN d'OpenClassrooms](https://openclassrooms.com/fr/courses/7192261-simulez-le-schema-de-votre-reseau-avec-cisco-packet-tracer/7444283-parametrez-les-vlan).
- Pratique : étapes 1 à 4 de l'exercice de la fiche réseau (3 VLAN, trunk, router-on-a-stick, DHCP).
- [ ] **Point de contrôle** : un PC du VLAN 10 obtient son IP par DHCP et joint le serveur du VLAN 20.

### Séance 5 : Filtrage et dépannage
- Lire : fiche réseau, sections 6 et 7.
- Pratique : étapes 5 et 6 de l'exercice (ACL étendue). Puis casse volontairement quelque chose (mauvais VLAN sur un port, trunk supprimé, passerelle fausse) et retrouve la panne avec la méthode de diagnostic.
- Ressource : [OpenClassrooms, entraînez-vous à résoudre une panne VLAN](https://openclassrooms.com/en/courses/7192261-simulez-le-schema-de-votre-reseau-avec-cisco-packet-tracer/7448871-entrainez-vous-a-resoudre-une-panne-vlan).
- [ ] **Point de contrôle** : schéma, plan d'adressage et fichier `.pkt` rangés dans `notes/`.

---

## Bloc B : Écosystème Microsoft

### Séance 6 : Installer le lab Windows
- Télécharger les ISO d'évaluation de Windows Server et Windows 11 Entreprise sur le [Microsoft Evaluation Center](https://www.microsoft.com/fr-fr/evalcenter).
- Créer un réseau interne (ou « réseau NAT ») dans VirtualBox / VMware pour que les VM se voient entre elles.
- Ressource : [IT-Connect, Windows Server 2025 : l'essentiel pour bien débuter](https://www.it-connect.fr/cours/windows-server-2025-essentiel-pour-bien-debuter/).
- [ ] **Point de contrôle** : la VM serveur a une IP fixe et les deux VM se pinguent.

### Séance 7 : Active Directory
- Lire : fiche Microsoft, sections 1 et 2.
- Ressource : [IT-Connect, notions de base de l'Active Directory](https://www.it-connect.fr/cours/notions-de-base-de-lactive-directory/).
- Pratique : étapes 1 à 4 de l'exercice (rôle AD DS, domaine `lab.local`, OU, utilisateurs et groupes **en PowerShell**).
- [ ] **Point de contrôle** : ton script de création d'utilisateurs est dans `notes/` et se relance sans erreur.

### Séance 8 : Partages et poste client
- Pratique : étapes 5 et 6 (partage réservé au groupe Compta, Windows 11 joint au domaine).
- Piège classique : si la jonction échoue, vérifie d'abord le DNS du poste. Il doit pointer vers le contrôleur de domaine.
- [ ] **Point de contrôle** : un utilisateur Commercial reçoit bien « Accès refusé » sur le partage Compta.

### Séance 9 : GPO
- Lire : fiche Microsoft, section 3.
- Ressource : [IT-Connect, débuter avec les stratégies de groupe](https://www.it-connect.fr/cours/debuter-avec-les-strategies-de-groupe-sous-windows-server/).
- Pratique : étapes 7 et 8 (lecteur `P:` mappé), puis une GPO de sécurité de ton choix : verrouillage de session après 10 minutes, ou blocage des clés USB.
- [ ] **Point de contrôle** : `gpresult /r` montre tes GPO appliquées.

### Séance 10 : Le côté cloud, Entra ID et MFA
- Lire : fiche Microsoft, sections 4 à 6.
- Ressource : [Microsoft Learn, parcours SC-900 sur les capacités de Microsoft Entra](https://learn.microsoft.com/fr-fr/training/paths/describe-capabilities-of-microsoft-identity-access/) (gratuit, en français).
- Pratique : compte [Azure for Students](https://azure.microsoft.com/fr-fr/free/students/), puis dans Entra ID : 2 utilisateurs, 1 groupe, MFA activée.
- [ ] **Point de contrôle** : se connecter avec un utilisateur de test et passer la MFA.

---

## Bloc C : Sauvegardes

### Séance 11 : Comprendre avant d'installer
- Lire : fiche sauvegardes, sections 1 à 5.
- Ressources :
  - [ANSSI, Les essentiels : sauvegarde des systèmes d'information](https://cyber.gouv.fr/sites/default/files/document/anssi_essentiels_sauvegarde-si_v1.1.pdf) (court, à lire en entier) ;
  - pour aller plus loin, [ANSSI, Fondamentaux de la sauvegarde des SI](https://messervices.cyber.gouv.fr/documents-guides/anssi_fondamentaux_sauvegarde_systemes_dinformation_v1.1.pdf) ;
  - [CNIL, Sécurité : sauvegarder](https://cnil.fr/fr/securite-sauvegarder).
- [ ] **Point de contrôle** : choisir un RPO et un RTO pour une PME de 20 personnes imaginaire, et justifier en 3 lignes.

### Séance 12 : Mettre en place la 3-2-1
- Pratique : étapes 1 à 3 de l'exercice de la fiche.
  - Côté Windows : Sauvegarde Windows Server, ou [Veeam Agent for Windows, édition gratuite](https://www.veeam.com/products/free/microsoft-windows.html) (Veeam est très répandu chez les MSP).
  - Copie « hors site » : [restic](https://restic.readthedocs.io/) vers un autre disque ou une autre machine.
- [ ] **Point de contrôle** : deux sauvegardes réussies, sur deux destinations différentes.

### Séance 13 : Incident simulé et restauration
- Pratique : étapes 4 à 6 (suppression ou chiffrement simulé, restauration chronométrée, procédure écrite).
- [ ] **Point de contrôle** : un camarade arrive à suivre ta procédure sans te poser de question.

---

## Bloc D : Bilan

### Séance 14 : Rendre le travail lisible
- Dessiner le schéma du lab complet (réseau, serveur, poste, sauvegardes), par exemple avec draw.io.
- Remplir la section « Étape 1 » de [ce que j'ai appris](../05-documentation/ce-que-j-ai-appris.md).
- Exercice de vulgarisation : explique en 5 phrases, sans jargon, à un gérant de PME :
  1. pourquoi séparer les caméras du réseau des postes ;
  2. pourquoi activer la MFA sur les comptes Microsoft 365 ;
  3. pourquoi OneDrive n'est pas une sauvegarde.
- [ ] **Point de contrôle** : la checklist de l'étape 1 du README principal est entièrement cochée.
