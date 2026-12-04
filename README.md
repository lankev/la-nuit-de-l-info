# Musée de la réussite

**Les Zinzins de l’espace · Nuit de l’Info 2026**

Incarnez Pingu et visitez un musée consacré aux réussites de l’humanité. Le quartier, ses habitants et les trois galeries se parcourent en vue subjective, en solo ou jusqu’à quatre joueurs. Les archives documentées sont accompagnées de sources. Les projections de 2046 sont signalées comme fictives.

**[Jouer dans le navigateur](https://script.google.com/macros/s/AKfycbz70vBaE7SwVyWatRGlYpeO7EeMEmAkTIAPIHudiZAzTNqIpuyIfuelJewuvzrL-HjT/exec)** · **[Classeur Google Sheets](https://docs.google.com/spreadsheets/d/1m-PypUmLv8YOpEyOwvD2G0Eea135JTPe47p80A9kQGM/edit?usp=sharing)**

## Jouer

| Commande | Action |
| --- | --- |
| ↑ / ↓ | Avancer / reculer |
| ← / → | Tourner |
| E | Parler à un habitant ou ouvrir un dossier |
| 1 / 2 / 3 | Saluer / danser / sauter |

Parlez à Milo près du point de départ pour obtenir votre première mission. Les quêtes de la bibliothèque, de la serre et de l’atelier vous conduisent dans les galeries. Elles débloquent des accessoires équipables dans le **Vestiaire**. Pour lancer la chasse aux fragments, demandez à Bao le registre des prêts.

## Débranchez le serveur !

1. Le premier joueur ouvre **Multijoueur**, crée un salon et partage son code.
2. Jusqu’à trois invités ouvrent la même URL, entrent le code et choisissent **Rejoindre**.
3. Déplacez-vous, lisez un dossier ou changez d’accessoire pour voir les mises à jour chez les autres joueurs.

Le jeu utilise des **canaux de données WebRTC**. Le navigateur de l’hôte relaie l’état aux autres invités dans une topologie en étoile. Les positions, emotes, accessoires, dossiers découverts et fragments s’échangent entre navigateurs. Apps Script sert la page, conserve temporairement les offres et réponses SDP et distribue les trois places d’invité. Le serveur de signalisation ne transporte pas l’état de jeu. Le salon dépend de l’onglet de l’hôte. Un service STUN aide à établir la connexion. Certains réseaux peuvent bloquer les connexions directes.

Références dans le projet Apps Script : `Code.gs:72` pour la signalisation, `Code.gs:92` pour l’attribution des places et `Pingu.html:196` pour la frontière entre appels Apps Script et envoi WebRTC.

## Le pingouin prend la page !

Le jeu s’ouvre directement sur la page principale déployée. Le jury peut jouer dans son navigateur, sans installation ni configuration. Pingu se déplace dans le quartier, consulte les archives et rencontre les autres joueurs sous forme de sprites dessinés en pixel art.

## Un café, deux sucres, trois erreurs dans les logs.

### Déploiement et configuration

Dans le projet Apps Script, `Code.gs` sert `Pingu.html` via `doGet()`. Déployez le projet comme **Application Web** et utilisez l’URL `/exec` pour la démonstration. La version publique permet de jouer et de consulter le résumé des logs sans compte ni code. L’historique utilise les propriétés du script.

Les chemins et lignes ci-dessous correspondent aux fichiers **dans l’éditeur Apps Script** de la version relevée pour ce rendu.

| Fichier et ligne | Rôle |
| --- | --- |
| `Pingu.html:6` | Déduplique les erreurs côté navigateur et les transmet à Apps Script. |
| `Pingu.html:18` | Capture les rejets de promesses non gérés. |
| `Code.gs:120` | Horodate et conserve les incidents par jour, avec leur nombre d’occurrences. |
| `Code.gs:141` | Reçoit les signalements client. |
| `Code.gs:145` | Journalise les exceptions côté serveur et les propage à l’appelant. |
| `Code.gs:163` | Branche la journalisation sur la signalisation, les salons et le chargement du jeu. |
| `Code.gs:173` | Affiche le rapport détaillé dans le journal d’exécution Apps Script. |
| `Code.gs:193` | Fournit le résumé public par catégorie, sans exposer les diagnostics bruts. |
| `Pingu.html:509` | Charge le journal dans la fenêtre **Logs**. |

### Démonstration

Ouvrez **Logs** pour consulter les incidents par période (24 heures, 3 jours ou 7 jours), niveau et recherche par composant ou message. Les lignes affichent l’heure de Paris et le nombre d’occurrences. Le stockage est plafonné par jour.

Pour ajouter un incident de test, tentez de rejoindre un salon inexistant avec le code `FFFFFFFFFF`, puis actualisez **Logs**. Ce scénario a produit une entrée **Client / WebRTC** et une entrée **Serveur / Salons multijoueurs**. Les éditeurs du projet peuvent aussi exécuter `afficherJournalErreurs` pour consulter les diagnostics détaillés.

## Prends tes ailes !

La capture du gestionnaire des tâches de Chrome indique **38 288 Ko** pour la ligne de l’onglet du jeu, soit environ **38 Mo** au moment de la mesure. Cette valeur est inférieure à 300 Mo pour cette ligne. La capture ne mesure ni le pic d’une partie complète ni la somme d’éventuels sous-processus de rendu distincts.
