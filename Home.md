# Wiki de mon projet chef d'œuvre

## Pitch du projet
quoi( problème) pour qui (utilisateurs) comment (solutions):

Avec la crise sanitaire, les difficultés économiques et les précarités ont augmenté pour de nombreux français la situation s'apprêtent à devenir un peu plus compliquées pour les ménages modestes. Afin d'éviter de se retrouver dans le rouge ( dépasser son budget) dans son compte bancaire, je voudrais réaliser une application web qui permet de gérer le budget. Le principe consiste  à calculer le solde restant dans le compte  à partir des dépenses quotidiennes et les entrées dans le compte bancaire de l'utilisateur. La gestion est réalisé via une notification qui est envoyé instantanément  au titulaire de compte . Cette notification sert à alerter l'utilisateur, du solde qui lui reste dans son compte bancaire **en tant réel**. Le plafond est fixé à 100 euros. la notification se déclenche dés que le titulaire du compte dépasse le plafond. Elle lui est adressé pour lui proposer un emprunt d'argent. L'utilisateur pourrait prétendre à un emprunt qui  est définie dans une fourchette comprise entre un minimum de 100 euro jusqu'à un maximum de 500 euros, avec des options qui augmentent en palier de 100 euros.
En se connectant à son compte, le client se rend à sa messagerie et prend connaissance de la proposition. Il aura  la possibilité   d'accepter la proposition d 'emprunt et de suivre le processus d'emprunt. Il pourra  de choisir la somme d'argent à emprunter. Comme il pourras également  ne pas l'accepter et ignorer l'offre tout simplement.


quoi( besoins) pour qui (rôles) comment (réponses aux besoins).

**Quoi** : 
Tout utilisateur en possession d'un IBAN pourrait créer un compte. Il le configura avec son code IBAN qui permet de récupérer les données relatives au relevée de son compte bancaire. 
L'utilisateur est maitre de son compte. Il a la capacité de gérer son budget. Il reçoit la notification qui l'informe du dépassement du plafond. 
 1. Lorsque son solde au compte est inférieur à 100 euro, il reçoit une proposition d'emprunt qui lui est adressé via une notification.  Il s'agit d'un crédit de consommation à des taux inférieures à celui quant il se retrouve au rouge.
    L'utilisateur  peut :
    -Accepter la proposition et suivre le processus à partir son espace personnel dans l'application.
    -Ignorer la proposition sans aucune action de sa part.


********Objectif: résumer tout ça en quelques phrases synthétiques(4/5 phrases).******

## Les utilisateurs de mon applications
Détailler le "qui", les rôles, qui fait quoi dans mon application.

* En tant qu'utilisateur  titulaire d 'un IBAN, je peux::
   1. Créer un compte via un formulaire d'inscription.
   2. Le valider

* En tant qu'utilisateur, je peux:
   1. Me connecter à mon espace personnel et le configurer avec mon numéro IBAN .
   2. je peux choisir ma banque à laquelle je suis affilié dans une liste.

* En tant qu'utilisateur, je peux:
   1. Réinitialiser mon  mot de passe, via un formulaire de réinitialisation.
   2. Valider mon nouveau mot de passe.

* En tant qu'utilisateur, à la réception de  la notification, je peux:
   1. Me connecter à mon espace personnel.
   2. Accéder à ma messagerie  et prend connaissance de la notification.
   3. Accepter  la proposition et suivre le processus d'emprunt.
   4. Ne pas accepter la proposition d'emprunt en ignorant la proposition. 

* En tant qu'utilisateur et en cas d'acceptation de la proposition d'emprunt, je peux:
   1. Choisir la somme parmi les options proposées qui augmentent par palier de 100euros et n'excédent pas 500 euros.
   2. Prendre connaissance et valider les CG (Conditions Générales) .

* En tant qu'utilisateur je peux retourner à la page d'accueil.
* En tant qu'utilisateur je peux me déconnecter de mon espace personnel à tout moment.

Administrateurs: un rôle qui permet de tout faire dans mon application, comme éditer, modifier, supprimer n'importe quelle données.
* la banque : car elle peut lui refuser sa validation d 'emprunt selon son profil bancaire.

## Identifier les principales fonctionnalités.

>  Créer un espace personnelle. 
>  Réinitialiser mon mot de passe 
>  Se connecter.
>  Se déconnecter .
>  Retourner à la page d'accueil
>  Configurer mon  espace personnel.
>  Ajouter un IBAN
>  Modifier un IBAN
>  Accéder à ma messagerie. 
>  Cliquer sur un lien pour emprunter.
>  Accéder à mon relevé de compte bancaire
>  Valider ma procédure d'emprunt
>  Choisir des options via un menue déroulant.
>  Accéder à mon historique ??
                          

                          



