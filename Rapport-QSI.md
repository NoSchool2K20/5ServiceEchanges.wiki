# Rapport de fin de projet QSI

## Sommaire

1. [Contexte](#contexte)
2. [Service d’échanges](#service-déchanges)
   1. [Gestion de l'équipe](#gestion-de-léquipe)
   2. [Réalisation](#réalisation)
	   1. [RabbitMQ et la gestion des messages](#rabbitmq-et-la-gestion-des-messages)
	   2. [Sendgrid et les envois d'email](#sendgrid-et-les-envois-demail)
	   3. [CSV et cron mensuelle d'envoi de factures](#csv-et-cron-mensuelle-denvoi-de-factures)
	   4. [CI CD](#ci-cd)
	   5. [Futur de l'application](#futur-de-lapplication)
   3. [Documentations](#documentations)
3. [Coordination du programme NoSchool](#coordination-du-programme-noSchool)
   1. [Gestion des équipes](#gestion-des-équipes)
   2. [Documentation](#documentation)
4. [Conclusions personnelles](#conclusions-personnelles)
   1. [Alexis](#Alexis)
   2. [Edouard](#Edouard)
   3. [Anass](#Anass)
   4. [Mathieu](#Mathieu)

## Contexte
La société Not Only a School - NoSchool - est une société nouvellement créée et qui souhaite se positionner
comme une plateforme de formation qualifiante en informatique à distance. Dans le cadre d'une création d'un MVP pour juin 2020, NoSchool nous à confié un périmètre de son projet.
Notre périmètre est constitué de deux grandes parties. La 1ère partie est sur l'aspect messagerie du projet. Elle consiste à mettre en place un service d'emailing avec les utilisateurs ainsi qu'une système de facturation. La deuxième partie est la partie DSI. Cette partie consiste à piloter l'intégralité des projets fournis aux différents groupe afin de livrer ce que NoSchool attends de nous.

## Service d’échanges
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

L'équipe s'est organisée de manière structurée. Mathieu et Anass ont travaillé ensemble sur le sujet RabbitMQ, Alexis et Edouard ensemble sur l'envoi de mail. Afin de rester coordonnée, nous avons mis en place un weekly meeting pour assurer l'avancement du projet et les points de blocages de chacun. Pour communiquer, l'équipe à dans un premier temps utilisé Slack, puis dans un second temps a migré sur Discord, outil plus adapté: possibilités de pouvoir utiliser un channel vocal pour faire des réunions mais aussi diffuser leurs écrans en direct.

### Réalisation

Notre projet à été rythmée en deux temps. Dans un premier temps, nous devions atteindre un MVP assez complet. 
Ce MVP à été quasiment atteint (4/6 stories), la partie manquante étant la manipulation du CSV. Du à des retards des différents groupes, nous avons décidé avec l'accord du client de retravailler sur le MVP, en décalant le rendu d'un mois. Notre partie à été peu affecté par ce changement de MVP : La seule chose supprimé étant la sauvegarde sur S3 demandé par le client. Avec le temps accordée en plus, nous avons réussis à mettre en place une solution complète répondant aux users stories.
Nous allons donc vous présenter notre réalisation dans l'ordre suivant : 
- RabbitMQ et la gestion des messages.
- Sendgrid et les envois d'email.
- Manipulation du CSV et cron mensuel
- La livraison 
- Projection dans la futur

#### RabbitMQ et la gestion des messages

RabbitMQ est un message broker, son rôle est de transporter et router les messages depuis les publishers vers les consumers. Le broker utilise les exchanges et bindings pour savoir si il doit délivrer, ou non, le message dans la queue.

Voici le fonctionnement global du broker :

Le publisher va envoyer un message dans un exchanger qui va, en fonction du binding, router le message vers la ou les queues. Ensuite un consumer va consommer les messages.

L'équipe à configuré rabbitMQ sur une instance SAAS [cloudamqp.com](https://crow.rmq.cloudamqp.com/). 
Un [schéma et des consignes préconisant les usages](https://github.com/NoSchool2K20/Organisation/wiki/RabbitMQ) a été mis en ligne a destination des équipes clientes de cette solution.
Des habilitations ont été données aux équipes leur permettant l'utilisation de RabbitMQ dans leurs projets. 
Pour standardiser les échanges, la structure JSON attendu dans les messages a été prescrite afin que tout le monde ait le même format. 

Voici un format de message JSON valable:
```javascript
{
    "personalizations": 
    [        
        {
            "to": 
            [                
                {
                    "email": "john.doe@noschool2k20.fr",
                    "name": "John Doe"
                }
            ],
            "subject": "Subject Sample"
        }
    ],
    "from": 
    {
        "email": "admin@noschool2k20.fr",
        "name": "NoReply NoSchool 2K20"
    },
    "content": 
    [        
        {
            "type": "text/plain",
            "value": "mail content..."
        }
    ]
}
```
Chaque prestataire a la responsabilité de pousser un message de ce format dans les différentes queues mise a disposition par la DSI.

la librairie [bs-amqp-connection-manager](https://github.com/amsross/bs-amqp-connection-manager) nous a permis d'interconnecter le code ReasonMl en protocole AMQP. 
L'implementation de cette librairie n’était pas évidente, nous avons sollicité le développeur de cette librairie afin d'avoir des exemples de son api, ce qui nous à permis d'également aiguiller nos camarades vers la [documentation que le développeur à mis en place](https://github.com/amsross/bs-amqp-connection-manager/issues/2).

L'implementation de la [consommation d'une file ReceiverElevPriv](https://github.com/NoSchool2K20/5ServiceEchanges/blob/master/src/ReceiverElevPriv.re):

Lors des recettes applicatives avec les fournisseurs de messages, nous avons constaté le blocage des messages dans les files. En effet, nous avons implementé l'acquitement du message si et seulement si le mail a été envoyé. Dans le cas contraire le message était remis en file et provoquait une loop infinie empechant le traitement des autres messages.

Nous avons implémente une **Dead Letter Queue**: une file dédiée au stockage des messages non conformes. Si l'envoi du mail ne peut aboutir, alors le message est stocké dans une file en vue d'un traitement de reprise ultérieur par un administrateur. On pourra ajouter la génération d'un mail de notification pour aviser le support de l'application qu'un message n'a pas pu être émis.
![RabbitMQQueues](https://zupimages.net/up/20/19/db7k.png)


#### Sendgrid et les envois d'email

![sendgrid Api](https://uiux.s3.amazonaws.com/style-guide/img/sg-twilio-lockup@2x.png)
Pour répondre aux stories, nous avons utilisé une API d'envoi d'email nommée Sendgrid. Avec un simple appel http, il est possible, avec un format JSON correct, d'envoyer des emails, d'avoir un listing des mails envoyées. Le JSON proposé par l'api est vraiment un modèle complexe, nous l'avons donc simplifié, il correspond au modèle JSON ci-dessus.Le seul inconvéniant de cette API est qu'elle est limité à 100 mails pour jour. A force d'utiliser l'API, nous avons également remarqué que parfois, certains mails envoyé à un mail outlook ne partent pas et sont bloqué par les serveurs outlook. Nous avons utilisée la librairie [bs-axios](https://github.com/meafmira/bs-axios) afin de faire un appel http vers l'api sendgrid. Concernant la gestion d'erreurs , elle à aussi été vérifié : 
-  En cas d'erreur liée au format de JSON, une queue "DLQ" à été crée afin de stocker les messages non traitée car il y a une erreur de JSON, ce qui permet un traitement manuel en cas de soucis. 
- En cas d'erreur plus classique, le message reste dans sa queue actuelle.

Le code qui permet de [gérer l'envoi des mails via un appel API a un fournisseur SAAS de mailing](https://github.com/NoSchool2K20/5ServiceEchanges/blob/master/src/SendMailAMQP.re)



#### CSV et cron mensuelle d'envoi de factures
Déclenché par Cron, a l'aide du binding [bs-cron](https://github.com/mikaello/bs-node-cron), le traitement d'envoi des factures produit l'envoi des factures aux clients de la solution
Le déclenchement de l'envoi est configuré dans le code via Cronjob à 8h00 le premier jour du mois

```javascript
let job =
  CronJob.make(
    //Every first day of month at 8 o clock send incoices using file invoices.csv
    `CronString("0 0 8 1 * *"),
    _ => {
      Js.log("Sending Invoices from invoices.csv for current Executed Each first day of month ");
      ReadCsv.parseCsv();
    },
    (),
  );
```

TODO 
CRONJOB de mise a blanc du fichier invoices.csv

// Firing every second, printing 'Just doing my job'
start(job);


........................................
** TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO **


#### CI CD

D'abord envisagé sur Heroku du fait de l'utilisation déjà réalisé de ce service en ligne, nous avons rencontré des difficultés pour compiler et lancer notre code. 

<img src="https://intia.fr/app/uploads/2019/07/clever-cloud-logo.png" alt="CleverCloud" width="200"/>
<img src="https://static-assets.cellar.services.clever-cloud.com/logos/nodejs.svg" alt="NodeJS Container" width="70"/>
  
L'utilisation de CleverCloud comme hébergeur s'est avéré d'une simplicité déconcertante. Notre choix s'est porté sur une instance d'application Node a git local. Le respect des quelques exigences de code nous ont permis de déployer efficacement notre [livrable](https://noschool5prd.cleverapps.io/). Restait a couvrir les aspects CI.
![cleverPanel](https://zupimages.net/up/20/19/qofv.png)
<img src="https://docs.travis-ci.com/images/TravisCI-Full-Color.png" alt="Travis" width="200"/>

TravisCI propose nativement les interactions avec Heroku, mais pas avec CleverCloud. Nous avons donc implémenté la CI travis en déclenchant [un Script shell](https://github.com/NoSchool2K20/5ServiceEchanges/blob/master/.travis/push.sh) après le build qui push le code via commit sur le PAAS NodeJS Clevercloud. 
![travisCI](https://zupimages.net/up/20/19/unny.png)

Des difficultées a faire fonctionner la CI travis Shell nous avaient fait tester une CI Circle Ci sur les conseils de l'équipe Forum. Cette CI est elle aussi fonctionnelle et nous permet d'avoir une CI travis pour toutes les branches et la Ci CircleCI dédié a la branche Master
[CI Travis CI Multibranche Pipiline](https://travis-ci.com/github/NoSchool2K20/5ServiceEchanges)
[CI Circle CI branche Master](https://app.circleci.com/pipelines/github/NoSchool2K20/5ServiceEchanges)

#### Futur de l'application

Quelques features à mettre en place par la suite
- Variables d'environnement pour l'api key sendgrid et les conf rabbitMQ
- Envoie de mail automatique au support de l'application lorsqu'un message erroné est reçu
- Enregistrement des données du CSV sur un filebucket 
- Ajout de tests 

### Documentations

L'intégralité des documentations technique se trouvent sur le wiki du projet Organisation.
Une documentation sur RabbitMQ est disponible:
[Documentations](https://github.com/NoSchool2K20/Organisation/wiki/RabbitMQ)

## Coordination du programme NoSchool

Cette partie concerne notre rôle de DSI. Pour bien s'organiser, deux personnes de notre groupe ont plus particulièrement travaillé la coordination du projet NoSchool. Mathieu (Tech Lead DevOps)  et Alexis (Chef de Projet)

### Gestion des équipes

Nous avons mis en place une organisation dans les différents groupes pour simplifier la communication. Dans chaque groupe il y a donc un représentant qui se joint à chaque réunion de groupe qu'on à mis en place. Celle-ci prends place le mardi après-midi. 
Afin de pouvoir collaborer plus facilement: 

 - Un canal d'échange partagé 
 - Une organisation **Git** afin de pouvoir rassembler le code de chaque groupe, afin de simplifier les accès à tous les codes et les documentations.

Très vite, nous avons du fournir une analyse des risques du projet. Le 1er risque exprimé est la montée en compétence sur plusieurs domaines pour chaque groupe. ReasonML, RabbitMQ, Travis, Irmin. Le 2nd risque est le retard qui risque d'arriver liée au manque de temps des différentes équipes. Enfin un risque pour notre équipe est la répartition du temps DSI/Projet.

### Documentation
Notre position centrale nous a obligé a livrer très vite des préconisations d’implémentations a partager largement avec les prestataires pour que tous les acteurs disposent des entrants nécessaires.
L'intégralité des documentations de la DSI se trouvent sur le wiki du projet Organisation disponible au lien suivant : 
[Documentation](https://github.com/NoSchool2K20/Organisation/wiki)
Ce wiki contient les informations utiles à toute les équipes, le résumé de chaque réunion ainsi que des documentations diverses.

### Plan d'action COVID19

Avec la situation exceptionnelle liée au confinement, nous avons du prendre des décisions afin de pouvoir faire avancer le projet. Slack est devenue obsolète faute de salons audio. C'est donc Discord qui l'a remplacé. En effet, ce logiciel nous permet d'avoir des salons audio pour chaque groupe ainsi qu'une organisation de channel permettant de bien relayer les informations entre les groupes. Nous avons également déplacé le rendu du projet au 11 mai, afin d'accorder du temps à tous les groupes. En effet, suite à des énormes retards, nous avons, en accord avec le client, revu en détail certains points du MVP : le sgbd sera SQLite, graphql est remplacé par RestJSON, la possibilité d'utiliser bucklescript au lieu du ReasonML natif.

#### Focus fin de cycle
A la fin du projet, les différents groupes ont fait face a des problèmes de livraison CI/CD. Plusieurs solutions ont émergées. Des CI/CD via CircleCI, d'autres sur Git. Il y a eu également un abandon de livraison sur Heroku pour privilégier CleverCloud / AWS. Au dernier point du Mardi 6 mai, chaque groupe est entré en phase de recette / correction de bug mineur exceptée le groupe 2 qui doit finir l'intégration d'une partie retardé du groupe 4. Au final, chaque groupe à réussis à livrer la version "requalifié" du projet.

Durant tout le projet, Nous avons répondu au maximum  à toute les questions de toute les équipes dès qu'un questionnement, qu'un conflit interne pouvait survenir. Cela à principalement pris forme en message privée sur discord, à des réunions inter-équipe afin de pouvoir clarifier les points flous et les différents questionnements.




## Conclusions personnelles
### Alexis

En charge de la partie DSI et d'une partie sur l'envoi de mail, j'ai essayé de travailler un maximum sur la partie DSI. En effet, l'envoi de mail étant une partie plutôt simple une fois ReasonML/bucklescript pris en main, il ne restait plus qu'a coordonnér les équipes. J'ai donc contribué longuement au projet par l'animation des réunions, l'organisation discord, les publications des rapports de réunions, et les différents contacts que les autres équipes ont pris avec moi pour des prises de décisions/questionnement. Le point le plus intéressant est le fait que notre position centrale nous oblige à connaître sur le bout des doigts les objectifs de chaque projet. C'est une expérience intéressante.

### Edouard
Ce projet a été l'occasion de découvrir un nouveau langage, et le fonctionnement d'un projet à l'échelle d'une classe entière. Le rôle de DSI n'a au final pas tant impacté les développements en raison de la répartition des tâches. Il reste quelque points à éclaircir sur le lien entre le projet et le sujet du cours, et le choix de la technologie.

### Anass

### Mathieu 
Un projet ou la remise en question a été nécessaire! Assurément, l'apprentissage de **ReasonMl** a été une difficulté a affronter. Notre rôle de DSI, a un temps, mis de coté la nécessite d'affronter de face les aspects code du projet. En effet, notre position centrale nous a obligé a livrer très vite des préconisations d’implémentations a partager largement avec les prestataires pour que tous les acteurs disposent des entrants nécessaires et suffisants a la réalisation de leur prestation et de façon a ce que la DSI garde un contrôle sur les exigences et assure une bonne cohérence d u produit fini. J'avais deja de bonnes connaissances en messaging mais sur un produit propriétaire IBM. J'ai pu découvrir le protocole **AMQP** de rabbitMQ et c'est profitable(j’espère pouvoir le réutiliser à l'avenir). Les choix d’implémentation que j'ai préconisé me semblent aujourd'hui répondre au besoins actuels du projet. La partie développement de notre projet a été là encore guidée par le protocole amqp, puisque le cœur de notre brique et l'utilisation des messages déposés dans les files. On a bénéficié d'un développeur réactif qui nous a accompagné dans l’implémentation de sa librairie, ouf, merci la communauté Open Source! Enfin, la mise en place de la partie CI a été l'occasion de découvrir autre chose que Jenkins. Encore une fois, les outils du marché sont exceptionnels et simplifient vraiment la tache aux développeurs ( encore quelque chose de réutilisable!) j’étais convaincu par le PAAS, je le suis encore plus. Donc, en résumé, ce projet de SI m'a ouvert a des technos que je ne connaissais pas, m'a forcé a changer mes habitudes, a réaliser que la conversion vers d'autres technos n'etait pas insurmontable et c'est **un bilan très positif** !!