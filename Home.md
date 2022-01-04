# Wiki de mon projet chef d'œuvre

## Pitch du projet
quoi( problème) pour qui (utilisateurs) comment (solutions):

Pour éviter se retrouver dans le rouge ( dépasser son budget) dans son compte bancaire, réaliser une application web qui permet de gérer son budget 
en se basant sur les dépenses quotidiennes et les entrées dans le compte bancaire. La gestion est réalisé via une notification ( sms ou e-mail )  envoyé instantanément  au titulaire de compte l'informant du solde qui lui reste **en tant réel**. Le plafond est fixé à 100 euros. Dés que le titulaire du compte bancaire affranchit le plafond ou le dépasse, une notification est envoyée instantanément avec  une proposition d'emprunt. la somme proposé est définie dans une fourchette comprise entre 100 euro à 300 euros, avec des options en palier de 50 euros.
En se connectant à son compte avec son identifiant ,le client se rend au lien de la notification et prend connaissance de la proposition. Il aura  la possibilité soit  d'accepter la proposition d 'emprunt et suivre le processus d'emprunt et pourra  choisir la somme d 'argent à emprunter, soit de ne pas l'accepter et ignorer l'offre complètement.


quoi( besoins) pour qui (rôles) comment (réponses aux besoins).

**Quoi** : 
Le client est maitre de son compte et a la capacité de gérer son budget dès la réception en temps réel de la notification  
 1. solde au compte < 100 proposition d 'emprunt (crédit de consommation);
    Le client peut :
    -Accepter la proposition 
    -Refuser la proposition


********Objectif: résumer tout ça en quelques phrases synthétiques(4/5 phrases).******

## Les utilisateurs de mon applications
Détailler le "qui", les rôles, qui fait quoi dans mon application.

* Toute personne peut s'inscrire et devenir client. Il:
   1. Peut créer un compte via un formulaire d'inscription.
   2. valider son inscription par un bouton 'valider'.

* En tant que client, je peux:
   1. Me connecter à mon espace personnelle et le configurer avec mon numéro IBAN en choisissant la banque à laquelle est affilié.
   2. le client peut choisir retrouver sa banque dans une  liste déroulante de principales banques françaises.

* En tant que client, je peux:
   1. Réinitialiser mon  mot de passe en cas d'oublie, via un formulaire de réinitialisation.
   2. Valider mon nouveau de passe par un bouton 'valider'.

* En tant que client, à la réception de  la notification, je peux:
   1. Me connecter à mon espace personnel.
   2. Accéder à sa messagerie  et prend connaissance de la notification.
   3. Accepter  en suivant le processus d'emprunt.
   4. Ne pas accepter la proposition d'emprunt via une autre case à cocher. 

* En tant que client et en cas d'acceptation de la proposition d'emprunt, je peux:
   1. Choisir la somme via les options proposé: il s'agit d'un menu déroulant de sommes qui augmentent par palier de 50euros et n'excédent pas 300 euros.
   2. Prendre connaissance des CG (Conditions Générales) et valider la case 'checkbox' dédiée.

* En tant que client je peux retourner à la page d'accueil via un lien pointant vers la cible de la page d'accueil.
* En tant que client je peux retourner à la page précédente via un lien pointant vers la cible de la page précédente.
* En tant que client je peux me déconnecter de mon espace personnel à tout moment.

Administrateurs: un rôle qui permet de tout faire dans mon application, comme éditer, modifier, supprimer n'importe quelle données.
* la banque : car elle peut lui refuser sa validation d 'emprunt selon son profil bancaire.

## Identifier les principales fonctionnalités.
>  Créer un espace personnelle de compte client.  
>  Se connecter.
>  Se déconnecter avec un lien de déconnexion.
>  Configurer mon  espace personnel.
>  Retourner à la page d'accueil
>  Réinitialiser le mot de passe.
>  Accéder à ma messagerie 
>  Cliquer sur un lien menant à la proposition.
>  Proposition d 'emprunt Cocher valider: choisir des options via un menue déroulant des sommes que je voudrais emprunter
                          Cocher refuser: si je ne veux pas emprunter d'argent.

                          


A ajouter dans la "Dashboard" du repository.
