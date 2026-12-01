# Fiche 01 : Le réseau en pratique

En dev web, le réseau est souvent « ce qui fait que `fetch()` marche ». Côté infra, c'est la première chose qu'on vérifie quand un client appelle en disant « plus rien ne marche ».

## 1. Adresse IP et masque

Une adresse IPv4 comme `192.168.10.25/24` se lit en deux parties :
- **Le réseau** : les 24 premiers bits, donc `192.168.10.0`.
- **La machine** : le reste, donc `.25`.

Le `/24` (ou masque `255.255.255.0`) dit où est la coupure. Un `/24` donne 256 adresses, dont 254 utilisables (la première est l'adresse du réseau, la dernière le broadcast).

| Notation | Masque | Adresses utilisables |
| --- | --- | --- |
| /24 | 255.255.255.0 | 254 |
| /25 | 255.255.255.128 | 126 |
| /26 | 255.255.255.192 | 62 |
| /28 | 255.255.255.240 | 14 |

Deux machines du même réseau se parlent directement. Pour sortir du réseau, une machine envoie tout à sa **passerelle** (souvent le routeur ou le pare-feu, en `.1` ou `.254`).

Les plages privées à connaître : `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.

## 2. DHCP : qui donne les adresses

Quand un PC s'allume, il crie « quelqu'un peut me donner une adresse ? » (DHCP Discover). Le serveur DHCP répond avec :
- une adresse IP et son masque,
- la passerelle,
- le ou les serveurs DNS,
- une durée de bail.

Retenir **DORA** : Discover, Offer, Request, Ack.

Symptôme classique : un PC en `169.254.x.x` n'a pas trouvé de serveur DHCP (adresse APIPA). Câble, VLAN ou serveur DHCP en cause.

## 3. DNS : traduire les noms

Le DNS traduit `intranet.client.local` en `192.168.10.5`. Types d'enregistrements utiles :

| Type | Rôle | Exemple |
| --- | --- | --- |
| A | nom vers IPv4 | `www` → `203.0.113.10` |
| CNAME | alias vers un autre nom | `webmail` → `outlook.office365.com` |
| MX | serveur mail du domaine | `client.fr` → `client-fr.mail.protection.outlook.com` |
| TXT | texte libre (SPF, DKIM, DMARC, vérifs M365) | `v=spf1 include:spf.protection.outlook.com -all` |
| PTR | IP vers nom (DNS inverse) | |

Dans une PME avec Active Directory, **le DNS interne est le contrôleur de domaine**. Si les postes utilisent le DNS de la box à la place, la connexion au domaine casse.

Commandes : `nslookup`, `Resolve-DnsName` (PowerShell), `dig` (Linux).

## 4. NAT : partager une IP publique

La PME a une seule IP publique et des dizaines de machines en `192.168.x.x`. Le routeur réécrit les adresses à la sortie (NAT/PAT) et garde une table pour renvoyer les réponses au bon poste.

Dans l'autre sens, pour rendre un service interne joignable depuis Internet, on fait une **redirection de port** (port forwarding). C'est aussi une porte d'entrée : un RDP (3389) exposé sur Internet est une des causes classiques de ransomware en PME.

## 5. VLAN : séparer sans recâbler

Un VLAN découpe un switch physique en plusieurs réseaux logiques. Exemple de découpage d'une PME :

| VLAN | Usage | Réseau |
| --- | --- | --- |
| 10 | Postes bureautiques | 192.168.10.0/24 |
| 20 | Serveurs | 192.168.20.0/24 |
| 30 | Invités / Wi-Fi visiteurs | 192.168.30.0/24 |
| 40 | Imprimantes, caméras, IoT | 192.168.40.0/24 |

- Un port **access** appartient à un seul VLAN (un PC).
- Un port **trunk** transporte plusieurs VLAN étiquetés (802.1Q), entre switchs ou vers le pare-feu.
- Pour passer d'un VLAN à l'autre, il faut un routeur ou un pare-feu, et c'est là qu'on filtre.

Intérêt sécurité : une caméra IP vulnérable ou un invité ne voit pas les serveurs.

## 6. Pare-feu : décider qui parle à qui

Un pare-feu applique des règles du type : *source, destination, port, action*. La bonne pratique est de **tout bloquer par défaut** et d'ouvrir seulement le nécessaire.

Ports à connaître par cœur :

| Port | Service |
| --- | --- |
| 22 | SSH |
| 25 / 587 | SMTP |
| 53 | DNS |
| 80 / 443 | HTTP / HTTPS |
| 88 | Kerberos (AD) |
| 389 / 636 | LDAP / LDAPS (AD) |
| 445 | SMB (partages Windows) |
| 3389 | RDP (bureau à distance) |

## 7. Méthode de diagnostic « plus d'Internet »

Remonter les couches, du plus proche au plus loin :
1. `ipconfig /all` : ai-je une IP valide (pas en 169.254), une passerelle, un DNS ?
2. `ping` de la passerelle : le réseau local fonctionne-t-il ?
3. `ping 1.1.1.1` : est-ce que je sors sur Internet ?
4. `nslookup google.com` : le DNS répond-il ?
5. `tracert` : où ça bloque ?

Si 3 marche mais pas 4, c'est le DNS. Si 2 ne marche pas, c'est local (câble, Wi-Fi, VLAN, DHCP).

## Mini exercice : un réseau de PME segmenté

Outil : [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer) (gratuit avec un compte Netacad) ou GNS3.

1. Pose un routeur, un switch, 2 PC, 1 serveur et 1 imprimante.
2. Crée 3 VLAN sur le switch : 10 (postes), 20 (serveurs), 40 (imprimante).
3. Configure le lien switch vers routeur en trunk, et fais du routage inter-VLAN sur le routeur (router-on-a-stick, une sous-interface par VLAN).
4. Mets un serveur DHCP pour le VLAN 10 et vérifie que les PC obtiennent une adresse.
5. Ajoute une ACL étendue sur le routeur : les postes (VLAN 10) peuvent joindre le serveur en HTTP et l'imprimante, mais l'imprimante (VLAN 40) ne peut pas joindre le VLAN serveurs.
6. Teste avec `ping` et note ce qui passe ou non.

À rendre dans `notes/` : une capture du schéma, ton plan d'adressage, et 3 lignes sur ce qui t'a posé problème.

## Pour aller plus loin
- [IT-Connect : les bases du réseau TCP/IP, IPv4 et IPv6](https://www.it-connect.fr/cours/les-bases-du-reseau-tcpip-ipv4-et-ipv6/)
- Calculatrice de sous-réseaux : essaie d'abord à la main, vérifie ensuite.
