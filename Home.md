#Wiki de mon projet chef d'œuvre

##Pitch du projet
quoi( problème) pour qui (utilisateurs) comment (solutions):

Pour éviter se retrouver dans le rouge ( dépasser son budget) dans son compte bancaire, réaliser une application web qui permet de contrôler son budget 
en se basant sur les dépenses quotidiennes et les entrées dans le compte bancaire. La gestion est réalisé via une notification ( sms , e-mail )  envoyé instantanément  au titulaire de compte l'informant du solde qui lui reste **en tant réel**. Le plafond est fixé à 100 euros. Dés que le titulaire du compte bancaire affranchit le plafond ou le dépasse, une notification est envoyée instantanément avec  une proposition d'emprunt. la somme proposé est définie dans une fourchette comprise entre 100euro à 300 euros, avec des options en palier de 50 euros.
En se connectant à son compte avec son identifiant et un mot de passe ,le client se rend au lien de la notification. Il aura  la possibilité soit  d'accepter la proposition d 'emprunt , soit de la refuser.
Une autre proposition d'épargne sera envoyé au client par un mail ou  un SMS. Cette notification lui sera proposé vers la fin de chaque mois, à la date du 28 de chaque mois. Elle se déclenche si le compte du client est soldé d'une somme supérieure ou égal à 100 euros. 

quoi( besoins) pour qui (rôles) comment (réponses aux besoins).

**Quoi** : Pour toutes personnes titulaire d 'un compte bancaire qui n' arrivent pas à gérer leur budget et se trouve fréquemment dans le rouge. Cette application leur permet de recevoir deux notifications différentes selon les deux cas décrit ci dessous: 
* 1. solde au compte < 100 proposition d 'emprunt (crédit de consommation);
* 1. Solde au compte > à 100 euros , proposition pour épargner.

**Rôles:** 
* Toute personne titulaire d'un compte bancaire : peut se connecter à son compte , accéder à la notification et décider suivant la proposition de l'accepter ou de la refuser.
* Tout futur client: peut s'inscrire et dès la création de son compte, il bénéficiera de cette application.  
* La banque: peut restreindre le client à accéder à son compte si ne respecte pas certaines règles générale d'utilisation ou représente un risque sur la sécurité  

Réponses aux besoins: 
Par le biais d'une notification, le client est informé en temps réel du solde qu'il lui reste et une proposition d'emprunt lui est proposé ou bien une proposition d 'épargne.

Objectif: résumer tout ça en quelques phrases synthétiques(4/5 phrases).

## Les utilisateurs de mon applications
Détailler le "qui", les rôles, qui fait quoi dans mon application.

* Le titulaire du compte ou tout nouveau client est responsable de la gestion de son solde. C'est lui qui accepte ou refuse la proposition d'emprunt/Investissement. 
* la banque : qui envoie la notification par le biais de l 'application.

Administrateurs: un rôle qui permet de tout faire dans mon application, comme éditer, modifier, supprimer n'importe quelle données.
* la banque : car elle peut lui refuser sa validation d 'emprunt selon son profil bancaire.

##Identifier les principales fonctionnalités.
>  Créer un compte client avec un e-mail et un mot de passe.
>  Vérification du titulaire par l 'envoie d'un code par sms.
>  Entrer le code et se connecter.
>  En cas d 'oublie de mot de passe ---> réinitialiser le mot de passe.
>  A la réception de la notification---> se connecter
>  proposition d 'emprunt ---> bouton valider, bouton refuser.
>  Si validation avoir prix connaissance des conditions et de la somme proposé ---> cocher pour accepter les conditions.
>  compte recrédité


A ajouter dans la "Dashboard" du repository.
