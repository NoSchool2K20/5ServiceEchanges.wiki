# Rapport de fin de projet QSI

## Sommaire

1. Résumé du projet
2. Partie Messagerie
   1. Gestion de l'équipe
   2. Réalisation
   3. Documentations
3. Partie DSI
   1. Gestion des équipes
   2. Documentations

## Résumé du projet
La société Not Only a School - NoSchool - est une société nouvellement créée et qui souhaite se positionner
comme une plateforme de formation qualifiante en informatique à distance. Dans le cadre d'une création d'un MVP pour juin 2020, NoSchool nous à confié un périmètre de son projet.
Notre périmètre est constitué de deux grandes parties. La 1ère partie est sur l'aspect messagerie du projet. Elle consiste à mettre en place un service d'emailing avec les utilisateurs ainsi qu'une système de facturation. La deuxième partie est la partie DSI. Cette partie consiste à piloter l'intégralité des projets fournis aux différents groupe afin de livrer ce que NoSchool attends de nous.

## Partie Messagerie
Ce projet consiste à déployer un serveur node qui écoute sur des channels RabbitMq afin de pouvoir envoyer des emails grâce à l'api Sendgrid.
Voici un rappel des Users stories qui ont été fourni dans la documentation de NoSchool:
- Story 1 : En tant que « système », je veux envoyer les factures par email le 1 er de chaque mois pour les étudiants facturables sur le mois précédent.
- Story 2 : En tant que « système », je veux sauvegarder un csv des étudiants facturés pour un mois.
- Story 3 : En tant que « système », je veux envoyer un email au « professeur » d’un cours à chaque fois que son
cours est télécharger pour l’informer
- Story 4 : En tant que « système », je veux envoyer un email à l’« admin » à chaque fois qu’un compte est créé
- Story 5 : En tant que « système », je veux envoyer un email à l’« admin » à chaque fois qu’une élévation de
privilège est demandée
- Story 6 : En tant que « système », je veux envoyer un email à l’« utilisateur » à chaque fois que sa demande
d’élévation de privilège est validée 

### Gestion de l'équipe

L'équipe s'est organisée de manière structurée. Mathieu et Anass ont travaillé ensemble sur le sujet RabbitMQ, et Alexis et Edouard ensemble sur l'envoi de mail. Afin de rester coordonnée, nous avons mis en place un weekly meeting afin de voir voir l'avancement du projet et les points de blocages de chacun. Pour communiquer, l'équipe à dans un premier temps utilisé Slack, puis dans un second temps a migré sur Discord, outil mieux maîtrisé avec des possibilités de pouvoir utiliser un channel vocal pour faire des réunions mais aussi diffuser leurs écrans en direct.

### Réalisation
- Parler de RabbitMQ
- Parler de Sendgrid
- Parler de notre solution de cron/manip CSV
- Code exemple?

### Documentations

L'intégralité des documentations technique se trouvent sur le wiki du projet.
Une documentation sur RabbitMQ est disponible, ainsi qu'une documentation sur SendGrid.

## Partie DSI

Cette partie concerne notre rôle de DSI. Pour bien s'organiser, nous avons décidé d’élire 2 personnes de notre groupe qui sont responsables de la communication pour le projet. Il s'agit de Mathieu et d'Alexis.

### Gestion des équipes
- Organsation des groupes : 1 chef par grp , donnez les noms
- Gestion des risques, les schemas qu'on à fait 
- Outillage : slack /discord organisation ..
- Réunion weekly avec les différents groupes 

### Documentation

L'intégralité des documentations de la DSI se trouvent sur le wiki du projet Organisation disponible au lien suivant : 
- mettre le lien et détaillé la documentation que l'on met dedans