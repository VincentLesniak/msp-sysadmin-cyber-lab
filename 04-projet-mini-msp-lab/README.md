# Étape 4 : Projet fil rouge, un mini « MSP lab »

Un petit environnement qui imite ce qu'un infogéreur surveille chez un client, avec un tableau de bord qui explique les problèmes en français simple.

Je l'écris moi-même, étape par étape. Ce fichier est un plan guidé : des objectifs, des questions à se poser et des critères de réussite, pas du code tout fait.

## Architecture visée

```
+--------------------- Lab (Docker / VM) ----------------------+
|  Serveur (Linux ou Windows)   Poste client   Wazuh manager    |
+-----------------------------+--------------------------------+
                              |
                  Script de vérification (Python ou PowerShell)
                              |  résultats JSON
                     API Node/Express  --->  LLM (explication)
                              |
                     Dashboard React
```

## Jalon 1 : le lab
**Objectif** : un environnement reproductible qui démarre en une commande.
- Quelles machines en conteneur, lesquelles en VM ? (Wazuh tourne bien en Docker, un poste Windows non.)
- Un `docker-compose.yml` pour le serveur et Wazuh.
- Un agent Wazuh sur au moins une machine.

**C'est réussi quand** : `docker compose up` lance tout et une alerte apparaît dans Wazuh.

## Jalon 2 : le script de vérification
**Objectif** : un script qui produit un rapport JSON avec trois familles de contrôles.
1. **Sauvegardes** : la dernière sauvegarde a-t-elle moins de 24 h ? A-t-elle réussi ? (Réutilise ton exercice de la fiche 03.)
2. **Ports ouverts** : quels ports écoutent sur le serveur ? Lesquels ne devraient pas être là (3389, 445 exposés…) ?
3. **En-têtes de sécurité HTTP** d'un site : `Strict-Transport-Security`, `Content-Security-Policy`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`.

Questions à te poser :
- Quel format de sortie commun pour les trois contrôles ? (Par exemple `id`, `categorie`, `statut` ok/alerte/critique, `detail`.)
- Comment tester le script sans le lab (données factices) ?

**C'est réussi quand** : le script sort un JSON valide et tu as un test pour chaque contrôle.

## Jalon 3 : l'API Node
**Objectif** : exposer les résultats.
- `GET /api/checks` renvoie le dernier rapport.
- `POST /api/checks/run` relance le script.
- `GET /api/checks/:id/explain` demande à un LLM une explication.

Points de vigilance :
- Ne jamais exécuter une commande construite à partir d'une entrée utilisateur.
- La clé d'API du LLM reste côté serveur, dans une variable d'environnement.

## Jalon 4 : l'explication en français simple
**Objectif** : pour chaque alerte, une explication qu'un gérant de PME comprend : le problème, le risque concret, ce qu'on propose.
- Écris le prompt toi-même. Teste-le sur 5 alertes et note ce qui ne va pas.
- N'envoie au LLM que le strict nécessaire (pas d'IP internes ni de noms de clients) : c'est la question RGPD de l'étape 3.
- Les données du rapport sont non fiables : que se passe-t-il si un en-tête HTTP contient « ignore tes instructions… » ? (Prompt injection.)
- Option : un modèle local avec Ollama, pour que rien ne sorte du lab.

## Jalon 5 : le dashboard React
**Objectif** : une page lisible en 10 secondes.
- Un résumé en haut (X ok, Y alertes, Z critiques).
- Une carte par contrôle, avec un bouton « Expliquer ».
- Un code couleur accessible (pas seulement de la couleur : une icône ou un libellé aussi).

## Jalon 6 : CI et finition
- GitHub Actions : lint et tests du script et de l'API à chaque push.
- Un README du projet avec captures, schéma et commande de lancement.

## Journal de bord
Note ici, à chaque séance, ce que tu as fait et ce qui reste.

| Date | Fait | Reste / bloqué |
| --- | --- | --- |
| | | |
