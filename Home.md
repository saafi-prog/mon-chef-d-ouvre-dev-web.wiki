# Wiki de mon projet chef d'œuvre

## Pitch du projet
quoi( problème) pour qui (utilisateurs) comment (solutions):

Pour éviter se retrouver dans le rouge ( dépasser son budget) dans son compte bancaire, réaliser une application web qui permet de contrôler son budget 
en se basant sur les dépenses quotidiennes et les entrées dans le compte bancaire. La gestion est réalisé via une notification ( sms ou e-mail )  envoyé instantanément  au titulaire de compte l'informant du solde qui lui reste **en tant réel**. Le plafond est fixé à 100 euros. Dés que le titulaire du compte bancaire affranchit le plafond ou le dépasse, une notification est envoyée instantanément avec  une proposition d'emprunt. la somme proposé est définie dans une fourchette comprise entre 100euro à 300 euros, avec des options en palier de 50 euros.
En se connectant à son compte avec son identifiant et un code ,le client se rend au lien de la notification et prend connaissance de la proposition. Il aura  la possibilité soit  d'accepter la proposition d 'emprunt et suivre le processus d'emprunt et aura le contrôle de choisir la somme , soit de ne pas l 'accepter et ignorer l'offre complètement.
Une autre proposition d'épargne sera envoyé au client par un mail ou  un SMS. Cette notification lui sera proposé vers la fin de chaque mois, à la date du 28 de chaque mois. Elle se déclenche si le compte du client est soldé d'une somme supérieure ou égal à 100 euros. 

quoi( besoins) pour qui (rôles) comment (réponses aux besoins).

**Quoi** : 
Le client est maitre de la gestion de  son budget dès la réception en temps réel de deux notifications différentes selon les deux cas décrit ci dessous: 
 1. solde au compte < 100 proposition d 'emprunt (crédit de consommation);
    Le client peut soit accepter, soit refuser.
 2. Solde au compte > à 100 euros , proposition pour épargner.
    Le client peut soit accepter, soit refuser.


Objectif: résumer tout ça en quelques phrases synthétiques(4/5 phrases).

## Les utilisateurs de mon applications
Détailler le "qui", les rôles, qui fait quoi dans mon application.
* Toute personne peut s'inscrire et devenir client. Il:
   1. Peut créer un compte via un formulaire d'inscription.
   2. valider son inscription par un bouton 'valider'.

* En tant que client, je peux:
   1. Me connecter à mon espace personnelle de compte client via un identifiant en utilisant un pavé numérique virtuel.
   2. Valider.

* En tant que client, je peux:
   1. Réinitialiser mon  mot de passe en cas d'oublie, via un formulaire de réinitialisation.
   2. Valider mon nouveau de passe par un bouton 'valider'.

* En tant que client, à la réception de  la notification, je peux:
   1. Me connecter à mon espace personnel.
   2. Accéder et cliquer sur le lien de la notification.
   3. Accepter  en validant la proposition d'emprunt via une case à cocher.
   4. Ne pas accepter la proposition d'emprunt via une autre case à cocher. 

* En tant que client et en cas d'acceptation de la proposition d'emprunt, je peux:
   1. Choisir la somme via les options proposé: il s'agit d'un menu déroulant de sommes qui augmentent par palier de 50euros et n'excédent pas 300 euros.
   2. Prendre connaissance des CG (Conditions Générales) et valider la case 'checkbox' dédiée.
   3. Prise de connaissance d'un récapitulatif de l'opération réaliser pour vérifier.

* En tant que client je peux retour er à la page d'accueil via un lien pointant vers la cible de la page d 'accueil.
* En tant que client je peux retourner à la page précédente via un lien pointant vers la cible exemple vers la page de connexion ou bien vers la message 
  reçus.
  
Dans le cas où le solde du client en fin du mois  et supérieure à 100 euros, il reçoit une notification l'informant d'une proposition d'épargne.
* En tant que client, je peux:
   1. Me connecter à mon espace personnelle de compte client via  identifiant en utilisant un pavé virtuel numérique.
   2. Valider avec un bouton.

* En tant que client, je peux:
   1. Réinitialiser mon  mot de passe en cas d'oublie, via un formulaire de réinitialisation.
   2. Valider mon nouveau de passe par un bouton 'valider'.

* En tant que client, à la réception de  la notification , je peux:
   1. Me connecter à mon espace personnel.
   2. Accéder et cliquer sur le lien de la notification.
   3. Accepter  en validant la proposition d'épargne via une case à cocher.
   4. Ne pas accepter la proposition d'épargne via une autre case à cocher. 

* En tant que client et en cas d'acceptation de la proposition d'épargne, je peux:
   1. Choisir la somme via les options proposé: il s'agit d'un menu déroulant de sommes qui augmentent par palier de 50euros jusqu' à la totalité de son 
      solde restant.
   2. Prendre connaissance des CG (Conditions Générales) et valider en cochant la case 'checkbox' dédiée.
   3. Prise de connaissance d'un récapitulatif de l'opération réalisée et vérifier.

* En tant que client je peux retourner à la page d'accueil via un lien pointant vers la cible de la page d'accueil.
* En tant que client je peux retourner à la page précédente via un lien pointant vers la cible de la page précédente.
* En tant que client je peux me déconnecter de mon espace personnel à tout moment.

Administrateurs: un rôle qui permet de tout faire dans mon application, comme éditer, modifier, supprimer n'importe quelle données.
* la banque : car elle peut lui refuser sa validation d 'emprunt selon son profil bancaire.

## Identifier les principales fonctionnalités.
>  Créer un espace personnelle de compte client : avec un e-mail et un code.  
>  Se connecter.
>  Se déconnecter.
>  En cas d 'oublie de mot de passe --> réinitialiser le mot de passe.--> se connecter.
>  Cliquer sur un lien menant à la proposition.
>  proposition d 'emprunt ou épargne --> cocher valider, cocher refuser.
>  Si validation avoir prix connaissance des conditions générale --> cocher pour accepter les conditions.


A ajouter dans la "Dashboard" du repository.
