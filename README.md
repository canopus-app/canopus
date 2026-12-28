# Canopus

Canopus est une application de suivi de statistiques pour Rocket League. Retrouve l'historique de tes parties, analyse tes sessions et suis l'évolution de ton MMR, sans quitter le jeu.

Gratuit. Disponible sur Windows 10 et 11. Français et anglais uniquement pour le moment.

### [Télécharger Canopus](https://github.com/canopus-app/canopus/releases/latest/download/Canopus-setup.exe)

![Interface de Canopus](images/canopus_all.png)

Canopus récupère automatiquement les informations de tes parties. Lance simplement l'application avant de jouer.

## Fonctionnalités

### Sessions

Consulte les statistiques de tes sessions de jeu : gains et pertes de MMR, victoires, défaites et performances par mode de jeu.

![Écran des sessions](images/canopus_sessions.png)


### Historique des parties

Retrouve le détail de chaque match, notamment le score, les buts, les arrêts et les démolitions.

![Historique des parties](images/canopus_matches.png)

### Progression

Visualise l'évolution de ton MMR et de tes rangs au fil du temps. Un calendrier te permet également de retrouver tes parties par date.

![Écran des statistiques](images/canopus_stats.png)

### Overlay en jeu

Affiche ton MMR et les statistiques de ta session directement dans Rocket League. À la fin de chaque match, Canopus affiche un récapitulatif de tes performances.

### Intégration Discord

Affiche ton activité en cours sur ton profil Discord. Cette intégration est facultative et peut être désactivée dans les paramètres.

## Installation

1. [Télécharge la dernière version de Canopus](https://github.com/canopus-app/canopus/releases/latest/download/Canopus-setup.exe).
2. Exécute le fichier `Canopus-setup.exe` et suis les instructions d'installation.
3. Lance Canopus, puis ouvre Rocket League.

Si Windows affiche le message « Windows a protégé votre ordinateur », clique sur **Informations complémentaires**, puis sur **Exécuter quand même**. Canopus n'a pas de signature payante, c'est pour ça que Windows affiche cette alerte.

Si Canopus affiche le message **Stats API coupée**, suis les instructions proposées dans l'application pour configurer la récupération des statistiques de Rocket League.

Pour profiter de l'overlay en jeu, sélectionne le mode d'affichage **sans bordure** dans les paramètres vidéo de Rocket League.

## Confidentialité

Canopus privilégie un fonctionnement local.

- Ton historique de parties est enregistré sur ton ordinateur, dans le dossier de l'application.
- Une copie de sauvegarde est conservée dans `Documents\Canopus`.
- Ton historique n'est envoyé nulle part.
- Les statistiques sont récupérées à partir des fichiers générés par Rocket League et de sa Stats API.
- Canopus ne modifie pas les fichiers du jeu.
- Les modifications de langue et d'options de lancement sont enregistrées dans les paramètres d'Epic Games.
- La connexion à Internet est utilisée pour vérifier la disponibilité des mises à jour.

## Mises à jour

Canopus se met à jour automatiquement lorsqu'une nouvelle version est disponible.

Tu peux également retrouver les différentes versions de l'application sur la page [GitHub Releases](https://github.com/canopus-app/canopus/releases).

## Désinstallation

Tu peux désinstaller Canopus depuis **Paramètres > Applications** dans Windows.

Ton historique de parties est conservé par défaut. Tu peux également choisir de supprimer les données locales lors de la désinstallation.

## Signaler un problème

Si tu rencontres un bug ou souhaites signaler un dysfonctionnement, ouvre une [Issue sur GitHub](https://github.com/canopus-app/canopus/issues) ou contacte-nous sur Discord.

Pour faciliter le diagnostic, tu peux joindre le fichier `journal.txt`, disponible dans le dossier suivant :

`%LOCALAPPDATA%\Canopus\data`

---

Canopus est un projet communautaire gratuit et non officiel. Il n'est ni affilié à Epic Games ou Psyonix, ni approuvé ou soutenu par ces entreprises.

Rocket League, ses logos de rang et ses icônes sont des marques et des œuvres protégées appartenant à Epic Games, Inc. ou à Psyonix LLC. Tous droits réservés.
