# Fiche 02 : L'écosystème Microsoft d'une PME

La grande majorité des PME tournent sur Windows. Un infogéreur passe ses journées entre l'Active Directory local, Microsoft 365 et Entra ID.

## 1. Windows Server et ses rôles

Windows Server est un Windows qu'on spécialise en lui ajoutant des **rôles** :
- **AD DS** : l'annuaire Active Directory (le contrôleur de domaine).
- **DNS** : presque toujours installé avec AD DS.
- **DHCP** : distribue les adresses.
- **Serveur de fichiers** : les partages réseau.
- **Impression**, **RDS** (bureau à distance), **WSUS** (mises à jour).

En PME, on trouve souvent un ou deux serveurs qui cumulent plusieurs rôles.

## 2. Active Directory, l'annuaire central

AD est une base qui contient les utilisateurs, ordinateurs et groupes de l'entreprise, et qui gère l'authentification (Kerberos).

Vocabulaire :
- **Domaine** : par exemple `client.local`. Toutes les machines jointes font confiance au contrôleur de domaine.
- **Contrôleur de domaine (DC)** : le serveur qui héberge l'annuaire. On en met idéalement deux.
- **OU (unité d'organisation)** : un dossier pour ranger les objets (par service, par site). On y applique des GPO.
- **Groupe** : sert à donner des droits. On ne donne jamais un droit directement à un utilisateur.

Bonne pratique pour les droits sur un partage, la méthode **AGDLP** simplifiée :
- les **utilisateurs** vont dans un **groupe global** métier (`GG_Compta`),
- ce groupe va dans un **groupe local** de ressource (`DL_Partage_Compta_RW`),
- c'est ce groupe local qui reçoit le droit sur le dossier.

Outils : *Utilisateurs et ordinateurs Active Directory* (`dsa.msc`), ou PowerShell :
```powershell
Get-ADUser -Filter * | Select-Object Name, Enabled
$mdp = Read-Host "Mot de passe initial" -AsSecureString
New-ADUser -Name "Alice Martin" -SamAccountName amartin -Path "OU=Compta,DC=client,DC=local" `
  -AccountPassword $mdp -Enabled $true -ChangePasswordAtLogon $true
Add-ADGroupMember -Identity GG_Compta -Members amartin
```

## 3. GPO : configurer des centaines de postes d'un coup

Une **stratégie de groupe** (GPO) est un ensemble de réglages appliqué à une OU. Exemples courants :
- politique de mots de passe et verrouillage de compte,
- mappage automatique d'un lecteur réseau,
- fond d'écran ou message légal,
- désactiver l'USB, bloquer le panneau de configuration,
- verrouillage de session après X minutes.

Ordre d'application : **L**ocal, **S**ite, **D**omaine, **OU** (LSDOU). La dernière appliquée gagne.

Commandes utiles sur un poste : `gpupdate /force` et `gpresult /r`.

## 4. Microsoft 365

M365 regroupe Exchange Online (mail), SharePoint et OneDrive (fichiers), Teams, et les applis Office. Pour le MSP, ça veut dire :
- créer les comptes et attribuer des **licences** (Business Basic, Standard, Premium),
- gérer les boîtes mail, les boîtes partagées, les alias,
- configurer le DNS du domaine (MX, SPF, DKIM, DMARC, voir la fiche réseau),
- gérer les droits de partage dans SharePoint et Teams.

## 5. Entra ID (ex-Azure AD) et MFA

**Entra ID** est l'annuaire cloud derrière M365. Beaucoup de PME sont en **hybride** : l'AD local est synchronisé vers Entra ID avec **Entra Connect**, pour que l'utilisateur ait le même compte partout.

La **MFA** (authentification multifacteur) demande une deuxième preuve (appli Authenticator, clé FIDO2). C'est la mesure qui bloque la grande majorité des vols de compte par phishing de mot de passe.

L'**accès conditionnel** (licence Business Premium) permet des règles comme « MFA obligatoire hors du bureau » ou « bloquer les connexions depuis l'étranger ».

## 6. Le lien avec la sécurité

- **Moindre privilège** : un utilisateur n'est pas administrateur de son poste. L'admin du domaine a un compte séparé de son compte de tous les jours.
- Un attaquant qui prend un poste cherche à remonter vers le contrôleur de domaine. C'est exactement ce que tu as vu côté offensif avec Exegol (BloodHound, Kerberoasting, etc.) : ici tu apprends à le rendre difficile.

## Mini exercice : un domaine AD en VM

1. Installe une VM **Windows Server** (ISO d'évaluation), IP fixe `192.168.50.10/24`, DNS pointant sur elle-même.
2. Ajoute le rôle **AD DS** et promeus le serveur en contrôleur d'un nouveau domaine `lab.local`.
3. Crée les OU `Utilisateurs/Compta`, `Utilisateurs/Commercial`, `Ordinateurs`.
4. Crée 4 utilisateurs (2 par service) **en PowerShell**, et les groupes `GG_Compta`, `GG_Commercial`.
5. Crée un partage `\\SRV\Compta` accessible en lecture/écriture uniquement au groupe Compta.
6. Installe une VM **Windows 11**, mets son DNS sur le serveur, joins-la au domaine.
7. Crée une GPO sur l'OU Compta qui mappe automatiquement le lecteur `P:` vers le partage.
8. Connecte-toi avec un utilisateur Compta, puis Commercial : vérifie qui voit quoi.

À rendre dans `notes/` : ton script PowerShell de création des utilisateurs et la sortie de `gpresult /r`.

Bonus côté cloud : avec ton adresse étudiante, ouvre un compte [Azure for Students](https://azure.microsoft.com/fr-fr/free/students/) (sans carte bancaire). Tu obtiens un tenant Entra ID : crée deux utilisateurs, un groupe, et active la MFA (paramètres de sécurité par défaut). Le bac à sable du programme développeur Microsoft 365 est aujourd'hui réservé à certains profils, ne compte pas dessus.

## Pour aller plus loin
- [Microsoft Learn : parcours AZ-800 (Windows Server hybride)](https://learn.microsoft.com/fr-fr/training/)
- Certification d'entrée : SC-900 (sécurité, conformité et identité Microsoft).
