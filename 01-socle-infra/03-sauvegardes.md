# Fiche 03 : Les sauvegardes

Face à un ransomware, la sauvegarde est souvent la dernière chose qui sépare une PME d'une fermeture. Une sauvegarde qu'on n'a jamais restaurée n'est qu'une hypothèse.

## 1. Sauvegarde, réplication, synchronisation

Ce n'est pas la même chose :
- **Synchronisation** (OneDrive, Dropbox) : si un fichier est chiffré par un ransomware, la version chiffrée est synchronisée partout.
- **Réplication** (RAID, réplica de VM) : protège contre une panne matérielle, pas contre une suppression ou un chiffrement.
- **Sauvegarde** : une copie à un instant T, conservée avec un historique, qu'on peut restaurer.

## 2. La règle 3-2-1 (et 3-2-1-1-0)

- **3** copies des données (l'original et 2 sauvegardes),
- sur **2** supports différents (disque local, NAS, bande, cloud),
- dont **1** hors site.

Version moderne, **3-2-1-1-0** :
- **1** copie hors ligne ou immuable,
- **0** erreur lors des tests de restauration.

## 3. Types de sauvegarde

| Type | Ce qui est copié | Restauration |
| --- | --- | --- |
| Complète | Tout | Simple, une seule sauvegarde |
| Incrémentale | Ce qui a changé depuis la dernière sauvegarde (quelle qu'elle soit) | Complète + toutes les incrémentales |
| Différentielle | Ce qui a changé depuis la dernière complète | Complète + la dernière différentielle |

Deux chiffres à fixer avec le client :
- **RPO** (Recovery Point Objective) : combien de données on accepte de perdre (ex. 24 h, donc une sauvegarde par jour).
- **RTO** (Recovery Time Objective) : en combien de temps il faut être reparti (ex. 4 h).

## 4. Immuabilité et isolement

Les ransomwares modernes cherchent et suppriment les sauvegardes avant de chiffrer. Parades :
- **Stockage immuable** : une sauvegarde qu'on ne peut ni modifier ni supprimer pendant X jours, même avec un compte admin (S3 Object Lock, dépôts immuables Veeam).
- **Air-gap** : une copie physiquement ou logiquement déconnectée (disque externe débranché en rotation, bande).
- **Comptes séparés** : le serveur de sauvegarde n'est pas dans le domaine, avec des identifiants différents et la MFA.
- **Chiffrement** des sauvegardes, surtout hors site.

## 5. Microsoft 365 aussi se sauvegarde

Microsoft garantit la disponibilité du service, pas la récupération de tes données à long terme (c'est le **modèle de responsabilité partagée**). Une corbeille vidée ou un compte supprimé peut faire perdre des mails et des fichiers. Les MSP ajoutent souvent une sauvegarde M365 dédiée.

## 6. Le test de restauration

À faire régulièrement et à documenter :
- restaurer un fichier isolé,
- restaurer une boîte mail ou un dossier,
- restaurer un serveur entier sur un environnement isolé et vérifier qu'il démarre,
- mesurer le temps réel et le comparer au RTO.

## Mini exercice : 3-2-1 et restauration sur ton lab

Sur la VM serveur de la fiche 02 (ou une VM Linux si tu n'as pas encore le domaine) :

1. Crée un dossier `C:\Donnees` avec quelques fichiers.
2. Configure une sauvegarde quotidienne :
   - Windows : **Sauvegarde Windows Server** (fonctionnalité à ajouter) vers un second disque virtuel,
   - ou Linux : `restic` ou `borg` vers un second disque.
3. Ajoute une deuxième destination « hors site » : un bucket S3 compatible gratuit ou une autre machine, avec `restic` par exemple.
4. Simule un incident : supprime le dossier, ou chiffre-le avec un petit script de ta main.
5. Restaure depuis chaque destination et chronomètre.
6. Rédige une fiche de procédure de restauration d'une page, compréhensible par un collègue qui ne connaît pas ton lab.

À rendre dans `notes/` : la procédure, les temps mesurés, et ton RPO / RTO.

Ce script de vérification te resservira dans le projet fil rouge (étape 4).

## Pour aller plus loin
- Les fiches pratiques « Sauvegardes » de [Cybermalveillance.gouv.fr](https://www.cybermalveillance.gouv.fr/)
- Documentation [restic](https://restic.readthedocs.io/)
