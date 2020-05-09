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

Notre projet à été rythmée en deux temps. Dans un premier temps, nous devions atteindre un MVP assez complet. 
Ce MVP à été quasiment atteint (4/6 stories), la partie manquante étant la manipulation du CSV. Du à des retards des différents groupes, nous avons décidé avec l'accord du client de retravailler sur le MVP, en décalant le rendu d'un mois. Notre partie à été peu affecté par ce changement de MVP : La seule chose supprimé étant la sauvegarde sur S3 demandé par le client. Avec le temps accordée en plus, nous avons réussis à mettre en place une solution complète répondant aux users stories.
Nous allons donc vous présenter notre réalisation dans l'ordre suivant : 
- RabbitMQ et la gestion des messages.
- Sendgrid et les envois d'email.
- Manipulation du CSV et cron mensuel
- La livraison 
- Projection dans la futur

1) RabbitMQ et la gestion des messages.

RabbitMQ est un message broker, son rôle est de transporter et router les messages depuis les publishers vers les consumers. Le broker utilise les exchanges et bindings pour savoir si il doit délivrer, ou non, le message dans la queue.

Voici le fonctionnement global du broker :

Le publisher va envoyer un message dans un exchange qui va, en fonction du binding, router le message vers la ou les queues. Ensuite un consumer va consommer les messages.

L'équipe à donc installé rabbitMQ et donner les accès à tout les équipes afin de pouvoir vérifier leurs corrects utilisation de RabbitMQ dans leurs projets. 
Nous avons également travaillé sur le modèle attendu dans les messages afin que tout le monde est le même format. Ce format à été principalement influencé par les attendus Sendgrid.
Voici un format de message JSON valable:
```
{
  "personalizations": [
    {
      "to": [
        {
          "email": "alexis.bels@hotmail.fr",
          "name": "Alexis Bels"
        }
      ],
      "subject": "Beau Sujet"
    }
  ],
  "from": {
    "email": "alexis.bels@outlook.fr",
    "name": "Alexis Belss"
  },
  "content": [{
    "type": "text/plain",
    "value": "corps du mail..."
  }]
}
```
Chaque groupe devra donc pousser un message de ce format dans les différentes queues mise en place par notre équipe.
Nous avons écris la partie qui permet de se connecter aux queues afin de pouvoir les dépilés grâce à la librairie bs-amqp-connection-manager. Nous avons également communiqué avec le développeur de cette librairie afin d'avoir des exemples de son api, ce qui nous à permis d'également aiguillé nos camarades vers la documentation que le développeur à mis en place.

Voici un exemple de gestion de la queue ReceiverElevPriv:
```JS
// Create a connetion manager
let connection = Amqp.connect([|amqp_url|], ());

Amqp.AmqpConnectionManager.on(
  connection,
  `disconnect(err => Js.Console.error(err)),
)
|> ignore;

Amqp.AmqpConnectionManager.on(
  connection,
  `connect(_ => Js.Console.info("connected "++queue_name++"!")),
)
|> ignore;

// Handle an incomming message.
let onMessage = (channel, msg: Amqp.Queue.message) => {
    Js.Console.log("receiver "++queue_name++": got message");
    let _ = SendMailAMQP.sendMail(msg, channel);    
  };

// Set up a channel listening for messages in the queue.
let channelWrapper =
  Amqp.AmqpConnectionManager.createChannel(
    connection,
    {
      "setup": channel =>
        // `channel` here is a regular amqplib `ConfirmChannel`.
        Js.Promise.(
          all([|
            Amqp.Channel.assertQueue(channel, queue_name, {"durable": true})
            |> then_(_ => resolve()),
            Amqp.Channel.prefetch(channel, 1),
            Amqp.Channel.consume(channel, queue_name, onMessage(channel)),
          |])
          |> then_(_ => resolve())
        ),
    },
  );
```


2) Sendgrid et les envois d'email

Pour répondre aux stories, nous avons utilisé une API d'envoi d'email nommée Sendgrid. Avec un simple appel http, il est possible, avec un format JSON correct, d'envoyer des emails, d'avoir un listing des mails envoyées. Le JSON proposé par l'api est vraiment un modèle complexe, nous l'avons donc simplifié, il correspond au modèle JSON ci-dessus.Le seul inconvéniant de cette API est qu'elle est limité à 100 mails pour jour. A force d'utiliser l'API, nous avons également remarqué que parfois, certains mails envoyé par un mail outlook ne partent pas et sont bloqué par les serveurs outlook. Nous avons utilisée la librairie bs-axios afin de faire un appel http vers l'api sendgrid. Concernant la gestion d'erreurs , elle à aussi été vérifié : 
-  En cas d'erreur liée au format de JSON, une queue "DLQ" à été crée afin de stocker les messages non traitée car il y a une erreur de JSON, ce qui permet un traitement manuel en cas de soucis. 
- En cas d'erreur plus classique, le message reste dans sa queue actuelle.

Voici la fonction qui permet de gérer l'envoi des mails.

```JS
let sendMail= (message) => {

  let headersDict =
  Js.Dict.(
    {
      let dict = empty();
      dict->set("Content-type", "application/json");
      dict->set("Authorization","Bearer MYAPIKEY")
      dict;
    }
  );
let headers = Axios.Headers.fromDict(headersDict);
  let _ = Js.Promise.(
    Axios.postDatac("https://api.sendgrid.com/v3/mail/send",{message}, Axios.makeConfig(~headers, ()))
    |> then_((response) => resolve(Js.log(response##data)))
    |> catch((error) => resolve(Js.log(error)))
  );
  ();
}
external jsonToObjects : Js.Json.t => Js.t({..}) = "%identity";
```

3) Manipulation du CSV et cron mensuel

4) Livraison

5) Futur de l'application

Avant le rendu , nous avons pensés à quelques features à mettre en place par la suite: 
- Envoie de mail automatique à la direction en cas de non traitement d'un json reçu en queue
- Enregistrement des données du CSV sur S3
- Ajout de tests 

### Documentations

L'intégralité des documentations technique se trouvent sur le wiki du projet Organisation.
Une documentation sur RabbitMQ est disponible:
[Documentations](https://github.com/NoSchool2K20/Organisation/wiki/RabbitMQ)

## Partie DSI

Cette partie concerne notre rôle de DSI. Pour bien s'organiser, nous avons décidé d’élire 2 personnes de notre groupe qui sont responsables de la communication pour le projet. Il s'agit de Mathieu et d'Alexis.

### Gestion des équipes

Nous avons mis en place une organisation dans les différents groupes pour simplifier la communication. Dans chaque groupe il y a donc un représentant qui se joint à chaque réunion de groupe qu'on à mis en place. Celle-ci prends place le mardi après-midi. Afin de pouvoir communiquer plus facilement, nous avions mis en place un slack. De plus, nous avons créer une organisation git afin de pouvoir rassembler le code de chaque groupe, afin de simplifier les accès à tous les codes et les documentations.

Très vite, nous avons du fournir une analyse des risques du projet. Le 1er risque exprimé est la montée en compétence sur plusieurs domaines pour chaque groupe. ReasonML, RabbitMQ, Travis, Irmin. Le 2nd risque est le retard qui risque d'arriver liée au manque de temps des différentes équipes. Enfin un risque pour notre équipe est la répartition du temps DSI/Projet.


Avec la situation exceptionnelle liée au confinement, nous avons du prendre des décisions afin de pouvoir faire avancer le projet. Slack est devenue obsolète. C'est donc Discord qui à remplacer Slack. En effet, ce logiciel nous permet d'avoir des salons audio pour chaque groupe ainsi qu'une organisation de channel permettant de bien relayer les informations entre les groupes. Nous avons également déplacé le rendu du projet au 11 mai, afin d'accorder du temps à tout les groupes. En effet, suite à des énormes retards, nous avons, en accord avec le client, revu en détail certains points du MVP : le sgbd sera SQLite, graphql est remplacé par RestJSON, la possibilité d'utiliser bucklescript au lieu du ReasonML natif.

A la fin du projet, les différents groupes ont fait face au problèmes des livraisons avec CI/CD sur Travis. Plusieurs solutions ont émergées. Des CI/CD via CircleCI, d'autres sur Git. Il y a eu également un abandon de livraison sur Heroku pour privilégié cleverCloud / AWS. Nous aurions du mieux nous organiser sur ce point afin d'avoir le même système de livraison. Au dernier point du Mardi 6 mai, chaque groupe est entrée en phase de recettage / correction de bug mineur exceptée le groupe 2 qui doit finir l'intégration d'une partie retardé du groupe 4. Au final, chaque groupe à réussis à livrer la version "requalifié" du projet.

Durant tout le projet, Nous avons répondu au maximum  à toute les questions de toute les équipes dès qu'un questionnement, qu'un conflit interne pouvait survenir. Cela à principalement pris forme en message privée sur discord, à des réunions inter-équipe afin de pouvoir clarifier les points flous et les différents questionnements.

### Documentation

L'intégralité des documentations de la DSI se trouvent sur le wiki du projet Organisation disponible au lien suivant : 
[Documentation](https://github.com/NoSchool2K20/Organisation/wiki)
Ce wiki contient les informations utiles à toute les équipes, le résumé de chaque réunion ainsi que des documentations diverses.

## Conclusion personnelle

### Alexis

En charge de la partie DSI et d'une partie sur l'envoi de mail, j'ai essayé de travailler un maximum sur la partie DSI. En effet, l'envoi de mail étant une partie plutôt simple une fois ReasonML/bucklescript pris en main, il ne restait plus qu'a coordonnée les équipes. J'ai donc contribué longuement au projet par l'animation des réunions, l'organisation discord, les publications des rapports de réunions, et les différents contacts que les autres équipes ont pris avec moi pour des prises de décisions/questionnement. Le point le plus intéressant est le fait que notre position nous oblige à connaître sur le bout des doigts les objectifs de chaque projet. C'est une expérience intéressante.

### Edouard

### Anass

### Mathieu
