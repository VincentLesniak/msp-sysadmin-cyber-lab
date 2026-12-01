# Étape 1 : Le socle infra d'une PME

Objectif : comprendre et savoir monter ce qu'on trouve dans presque toutes les PME, un réseau segmenté, un domaine Windows avec Microsoft 365 et des sauvegardes qu'on sait restaurer.

| Fiche | Exercice |
| --- | --- |
| [01 - Réseau en pratique](01-reseau.md) | Réseau segmenté en 3 VLAN dans Packet Tracer |
| [02 - Écosystème Microsoft](02-ecosysteme-microsoft.md) | Domaine AD en VM avec utilisateurs, groupes, GPO et partage |
| [03 - Sauvegardes](03-sauvegardes.md) | Sauvegarde 3-2-1 et vrai test de restauration |

Ordre conseillé : réseau, puis Microsoft (le domaine AD a besoin du DNS), puis sauvegardes (on sauvegarde le serveur monté juste avant).

Matériel : un PC avec 16 Go de RAM idéalement, VirtualBox ou VMware Workstation Player, les ISO d'évaluation gratuites de Windows Server (180 jours) et Windows 11 Entreprise (90 jours) sur le [Microsoft Evaluation Center](https://www.microsoft.com/fr-fr/evalcenter).
