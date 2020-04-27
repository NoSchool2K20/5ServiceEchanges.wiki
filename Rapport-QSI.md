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
4. Conclusion personelle
   1. Alexis
   2. Edouard
   3. Anass
   4. Mathieu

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

L'équipe s'est organisée de manière structurée. Mathieu et Anass ont travaillé ensemble sur le sujet RabbitMQ, Alexis et Edouard ensemble sur l'envoi de mail. Afin de rester coordonnée, nous avons mis en place un weekly meeting afin de voir voir l'avancement du projet et les points de blocages de chacun. Pour communiquer, l'équipe à dans un premier temps utilisé Slack, puis dans un second temps a migré sur Discord, outil mieux maîtrisé avec des possibilités de pouvoir utiliser un channel vocal pour faire des réunions mais aussi diffuser leurs écrans en direct.

### Réalisation
- Parler de RabbitMQ
- Parler de Sendgrid
- Parler de notre solution de cron/manip CSV MVP -> Ce que devrait faire pour avoir un modèle complet.
- Code exemple?

### Documentations

L'intégralité des documentations technique se trouvent sur le wiki du projet.
Une documentation sur RabbitMQ est disponible, ainsi qu'une documentation sur SendGrid.

## Partie DSI

Cette partie concerne notre rôle de DSI. Pour bien s'organiser, nous avons décidé d’élire 2 personnes de notre groupe qui sont responsables de la communication pour le projet. Il s'agit de Mathieu et d'Alexis.

### Gestion des équipes

Nous avons mis en place une organisation dans les différents groupes pour simplifier la communication. Dans chaque groupe il y a donc un représentant qui se joint à chaque réunion de groupe qu'on à mis en place. Celle-ci prends place le mardi après-midi. Afin de pouvoir communiquer plus facilement, nous avions mis en place un slack. De plus, nous avons créer une organisation git afin de pouvoir rassembler le code de chaque groupe, afin de simplifier les accès à tous les codes et les documentations.

Très vite, nous avons du fournir une analyse des risques du projet. Le 1er risque exprimé est la montée en compétence sur plusieurs domaines pour chaque groupe. ReasonML, RabbitMQ, Travis, Irmin. Le 2nd risque est le retard qui risque d'arriver liée au manque de temps des différentes équipes. Enfin un risque pour notre équipe est la répartition du temps DSI/Projet.


Avec la situation exceptionnelle liée au confinement, nous avons du prendre des décisions afin de pouvoir faire avancer le projet. Slack est devenue obsolète. C'est donc Discord qui à remplacer Slack. En effet, ce logiciel nous permet d'avoir des salons audio pour chaque groupe ainsi qu'une organisation de channel permettant de bien relayer les informations entre les groupes. Nous avons également déplacé le rendu du projet au 11 mai, afin d'accorder du temps à tout les groupes. En effet, suite à des énormes retards, nous avons, en accord avec le client, revu en détail certains points du MVP : le sgbd sera SQLite, graphql est remplacé par RestJSON, la possibilité d'utiliser bucklescript au lieu du ReasonML natif.

Nous avons tenté au maximum de répondre à toute les questions de toute les équipes dès qu'un questionnement, qu'un conflit interne pouvait survenir. 

### Documentation

L'intégralité des documentations de la DSI se trouvent sur le wiki du projet Organisation disponible au lien suivant : 
- mettre le lien et détaillé la documentation que l'on met dedans

## Conclusion personnelle

### Alexis

En charge de la partie DSI et d'une partie sur l'envoi de mail, j'ai essayé de travailler un maximum sur la partie DSI. En effet, l'envoi de mail étant une partie plutôt simple une fois ReasonML/bucklescript pris en main, il ne restait plus qu'a coordonnée les équipes. J'ai donc contribué longuement au projet par l'animation des réunions, l'organisation discord, les publications des rapports de réunions, et les différents contacts que les autres équipes ont pris avec moi pour des prises de décisions/questionnement. Le point le plus intéressant est le fait que notre position nous oblige à connaître sur le bout des doigts les objectifs de chaque projet. C'est une expérience intéressante.

### Edouard

### Anass

### Mathieu
