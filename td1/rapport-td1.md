# TD1 — Mon appareil, Internet et le Web
Ce fichier sert à noter **mes réponses au fur et à mesure**. Ne pas y renseigner de nom, prénom, numéro étudiant, groupe, mot de passe ou jeton. Le rapport reste dans mon Codespace personnel tant que je ne le publie pas sur GitHub.

## Avant de commencer — formation Codespaces
- J'ai ouvert mon Codespace depuis GitHub :
- J'ai repéré l'Explorateur, l'éditeur et le terminal :
- J'ai ouvert ce rapport et rédigé une phrase :
- Je distingue le dépôt public de mon Codespace personnel :
- Pour les commandes locales, j'utilise mon ordinateur ou celui du voisin si tablette :

## Exercice 1 — Les outils que j'utilise déjà
Compléter avec mes propres mots la colonne de droite ; le premier exemple est fourni.

| Exemple | Ce que c'est | À quoi cela sert-il ? |
| --- | --- | --- |
| Windows / macOS | Système d'exploitation | Faire fonctionner l'appareil et lancer les applications. |
| Firefox / Chrome | Navigateur | |
| Google Search | Moteur de recherche | |
| GitHub Codespaces | Service donnant accès à une machine distante | Permet de créer, modifier et tester des fichiers de code. Leur publication sur GitHub ou via un port Web est une action distincte. |
| frise-histoire-web.html | Fichier | |
| Internet | Réseau de réseaux | |
| Serveur Web | Logiciel qui répond aux demandes de pages | |

**Attention — public ou privé ?** Votre Codespace est personnel. Le dépôt de départ de BUT TC Toulon appartient à l’enseignant et est public. Une page rendue accessible par un **port Web public** ou un fichier publié sur un **dépôt GitHub public** peut être consulté par d’autres. **Nous n’utilisons pas les outils Git pour ces TD.** Ne publiez pas vos rapports ni de données personnelles.

## Exercice 2 — Retrouver et ouvrir un fichier
- Poste local (ordinateur ou celui du voisin) : dossier où le fichier a été téléchargé :le dossier **Téléchargements** (`Downloads`) de mon Mac, retrouvé avec le Finder.
- Dans le navigateur, je vois :une page mise en forme intitulée « Une brève histoire du Web », avec un grand titre, des sous-titres et des paragraphes qui présentent les grandes dates du Web (par exemple Tim Berners-Lee qui propose le World Wide Web au CERN, puis le navigateur Mosaic). Aucune balise n'est visible, et l'adresse commence par `file:///`.
- Dans un éditeur de texte brut, je vois :le code source du fichier, c'est-à-dire le même texte mais entouré de balises HTML comme `<!DOCTYPE html>`, `<head>`, `<body>`, `<h1>`, `<h2>`, `<p>`, `<section>`, `<article>` ou `<a>`.
- Dans Codespaces, je repère ces balises :`<h1>Une brève histoire du Web</h1>` pour le titre principal et `<p>` pour les paragraphes, par exemple `<p>Le navigateur Mosaic contribue à populariser le Web graphique.</p>`.
- Le fichier a-t-il changé ? Ce qui explique la différence d'affichage :non, c'est exactement le même fichier. L'éditeur montre le texte source brut tel qu'il est écrit, balises comprises, alors que le navigateur interprète ces balises pour afficher la page mise en forme (un grand titre pour `<h1>`, des paragraphes pour `<p>`).

## Exercice 3 — Le terminal donne des instructions à l'OS
- POSTE LOCAL : commande `pwd`, ce que j'obtiens :`/Users/jovisblanc`, c'est-à-dire mon dossier personnel sur mon Mac.
- POSTE LOCAL : commande `dir` ou `ls`, ce que je vois :le contenu de mon dossier personnel, avec des dossiers (`Applications`, `Desktop`, `Documents`, `Downloads`, `Library`, `Movies`, `Music`, `Pictures`, `Public`, `png`) et quelques fichiers (des PDF et une image `.png`). Les dossiers sont affichés en anglais (`Downloads`, `Desktop`), alors que le Finder les montre en français (Téléchargements, Bureau).
- CODESPACES : commande `pwd`, ce que j'obtiens :`/workspaces/…`, c'est-à-dire le dossier du projet sur la machine Linux distante.
- CODESPACES : commande `ls`, ce que je vois :le contenu du projet, notamment le dossier `td1`.
- CODESPACES : effet de `cd td1/donnees`, puis de `cd ..` : je suis entré dans le sous-dossier `donnees` du dossier `td1`, et `ls` affiche les fichiers de données du TD (…).

- ### Observation
Les deux terminaux n'affichent pas les mêmes dossiers. Sur mon Mac, `pwd` commence par `/Users/` et je vois mes fichiers personnels. Dans Codespaces, `pwd` commence par `/workspaces/` et je vois les dossiers d'une machine Linux distante, pas ceux de mon ordinateur.

## Exercice 4 — Diagnostic réseau sur le poste local et terminal simulé
- **POSTE LOCAL** (ou ordinateur du voisin) : mon résultat de `ping 127.0.0.1` : 4 paquets envoyés, 4 reçus, 0 % de perte, temps moyen d'environ 0,2 ms. Mon ordinateur se répond à lui-même, sans passer par le réseau.
- **POSTE LOCAL** : mon résultat de `ping example.org` ou le message d'erreur : `ping: cannot resolve example.org: Unknown host`. Le nom n'a pas pu être traduit en adresse IP à ce moment-là (échec DNS).
- **POSTE LOCAL** : ce que montre `nslookup example.org` : la commande est restée bloquée sans afficher de résultat, je l'ai arrêtée avec Ctrl+C.
- **POSTE LOCAL** : ce que montre `tracert` / `traceroute example.org` : le nom a été résolu en 172.66.157.237 (example.org a plusieurs adresses). Le trajet compte 10 étapes : la passerelle de l'université de Toulon (`gateway.univ-tln.fr`), le réseau RENATER (Toulon, Marseille, Paris), puis Cloudflare à Paris, jusqu'à la destination. Les temps vont en général de 15 à 35 ms, avec quelques pics jusqu'à 190 ms.
- **CODESPACES** : j'ai affiché `td1/terminal-reseau.html` par le port 8000, resté **Private** : oui, avec `python3 -m http.server 8000 --bind 0.0.0.0`, puis l'onglet Ports (port 8000 en Private) et « Ouvrir dans le navigateur ».
- Sur la simulation du premier `ping`, j'observe 4 paquets envoyés, 4 réponses et 0 % de perte
- Sur le second `ping`, que signifie « 4 packets transmitted, 0 received, 100% packet loss » ? Quatre sondes ont été envoyées, aucune réponse n'est revenue : 100 % de perte sur ce test.
- Pourquoi ce résultat ne prouve-t-il pas que tout Internet est en panne ? Parce que le test ne concerne qu'une seule cible : elle peut être éteinte, ou un pare-feu peut bloquer les pings, alors que le reste d'Internet fonctionne. Ici, aucune réponse ne veut pas dire panne.
- Dans la simulation, `nslookup` indique quoi ? L'adresse IP que le DNS associe au nom de domaine, c'est-à-dire la traduction du nom en adresse IP.
- Dans `traceroute`, les astérisques `* * *` signifient quoi ? Qu'une étape du trajet n'a pas répondu aux sondes dans le temps imparti. Elle reste invisible, mais le trajet peut continuer normalement après.
- Une différence entre mon résultat réel et la simulation : mes résultats réels dépendent de mon réseau et du moment (le DNS a d'abord échoué puis a fonctionné quelques minutes plus tard, et mon traceroute n'a montré aucune étape `* * *`), alors que la simulation affiche des exemples fixes, préparés à l'avance, sans aucune vraie commande réseau.

## Exercice 5 — Transfert entre le poste local et Codespaces
- Fichier créé sur le poste local :
- Comment je l'ai envoyé vers le dossier `td1/` dans Codespaces :
- Ce que j'ai vérifié dans l'éditeur Codespaces :
- Fichiers déjà présents dans le dossier `td1/donnees` :
- Comment j'ai téléchargé mon fichier depuis Codespaces vers le poste local :
- Pourquoi un fichier présent dans Codespaces n'est-il pas automatiquement dans mes Téléchargements ?

## Exercice 6 — Distinguer un fichier local et une page Web
- Début de l'adresse de la frise téléchargée : `file:` ou autre :
- Début de l'adresse de la frise sur le portail : `https:` ou autre :
- Ce que les deux présentations ont en commun :
- Quelle est la différence entre les deux origines du document ?
- Quel logiciel est le client pour la page du portail ?
- Que se passe-t-il pour une adresse de document inexistant ?
- Au TD2, que permettront le serveur Codespaces et `curl` ?

## Exercice 7 — Deux mini-diagnostics
Choisir deux situations du TD, ne remplir que les deux lignes ci-dessous.

| Situation choisie | Mon hypothèse | Le test que je ferais | Ce que j'en déduirais et les limites |
| --- | --- | --- | --- |
| Première situation : | | | |
| Seconde situation : | | | |

## Bilan personnel
- Une chose que je comprends mieux maintenant :
- Une chose que je voudrais revoir :
