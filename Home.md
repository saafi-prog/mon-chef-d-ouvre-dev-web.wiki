# Wiki de mon projet chef d'œuvre BANKING

# Résumé de mon projet
Avec la crise sanitaire, les difficultés économiques et les précarités ont augmenté pour de nombreux français  dont la situation s'apprêtent à devenir un peu plus compliquées pour les ménages modestes. les pouvoirs d'achat d 'achat ont diminuée suite à l 'augmentation des prix des produits de premières nécessité et notamment le prix du carburant qui à lui seul tout un budget lui est consacré et vient rogner dans le budget réservé aux dépenses quotidienne comme  les courses. En conséquence, Il se retrouve dans l'incapacité de bien gérer son budget et est endetté à son insu. Il n'arrive pas à arrondir ses fins de mois malgré les efforts consacré pour s'en sortir. Afin d 'aider les ménages à contourner ses difficultés, une réponse pour soulager ces frustrations est nécessaire.
Banking est une application web qui permet de gérer le budget en temps réel. Le principe consiste  à calculer le solde restant dans le compte bancaire à partir des dépenses quotidiennes et les recettes. L'application est destinée à toutes les personnes ayant un compte BANCAIRE avec un IBAN valide. Elle  s'adresse tout particulièrement à toutes personnes qui se retrouve en difficulté financières vers les fins des mois . La gestion est réalisé via une notification qui est envoyé instantanément au titulaire de compte . Elle sert à alerter l'utilisateur, du solde qui lui reste dans son compte bancaire **en tant réel** avant que ce dernier se retrouve dans le rouge. Le plafond est fixé à 100 euros. La notification se déclenche dés que le titulaire du compte dépasse ce plafond. Elle lui est adressé pour l'informer du solde qui lui reste, et l'inviter à réaliser un emprunt d'argent. L'utilisateur pourrait prétendre à un emprunt qui  est définie dans une fourchette comprise entre un minimum de 100 euro jusqu'à un maximum de 500 euros, avec des options qui augmentent en palier de 100 euros.
En se connectant à son compte, l'utilisateur se rend à sa messagerie et prend connaissance de la proposition. Il aura  la possibilité   d'accepter la proposition d 'emprunt et de suivre le processus d'emprunt. Il pourra la possibilité de choisir la somme d'argent à emprunter. Comme il pourras également  ne pas l'accepter et ignorer l'offre tout simplement.


# Benchmark, étude de la concurrence

Les banques : 
* Gestion asynchrone du compte bancaire par rapport aux dépenses. 
* L'utilisateur se retrouve dans le rouge sans être averti du dépassement de son solde.   
* Imposer des taux excessif si retrait au delà de ses capacités financières, ce qui conduit l'endettement.
* Se retrouver en difficulté financière qui s'accumule au fil des mois.
* La demande d'emprunt passe par une procédure complexe et les délais de réponse sont longs.
* L'utilisateur est tributaire de la réponse qui lui serais réservé suite à une demande d 'emprunt.
* Aucune garanti d'une réponse favorable.
* Manque de clarté par rapport au taux pratiqué pour un prêt.
* Décalage entre le solde affiche par rapport au solde réel.
  
Avec l'application BanKing: 
* Application simple d'utilisation directe dans son contenue et ces propositions, claire et facile à son utilisation.  
* Gestion en temps réel de son budget via l'application BanKing: le solde représente réellement la somme détenu au moment de la consultation du relevé bancaire
* Le client es averti en temps réel du dépassement du seuil fixé avant de se retrouver dans le rouge via une notification dédiée
* Anticiper les mauvaises surprises suite aux dépenses au delà de ses capacités financières.
* Proposer à l'utilisateur la possibilité de réaliser une demande un emprunt d'argent via l 'application BanKing, au lieu de retrouver dans le rouge.
* L'utilisateur décide en toute connaissance de cause de l 'acceptation ou du refus de la proposition d 'emprunt et ne plus subir les conséquences du retrait au delà de ces capacités financières.
* L'utilisateur est responsable des conséquences de ses décisions.
* L'emprunt  permettra de finir confortablement les fins des mois sans se soucier de se retrouver dans le rouge.
* L'utilisateur décide la somme à emprunter sans avoir recours à l 'accord de son conseiller bancaire.  
* Gérer son compte d'une manière plus responsable et consciencieuse.
* L'application permet de gérer plusieurs compte à la fois et en temps réel. Il luis suffit de configurer son compte utilisateur et de rajouter ou modifier son IBAN.
* Respecter la volonté de détenteur d'un compte bancaire d'avoir un emprunt à une somme dont il choisit le montant.
* Prise en compte rapide et effective de la demande d'emprunt dans la journée ce qui permet les délais d'attente long observé dans les autres banques.
* Eviter la frustration et la déception des titulaire de compte. 

# Public, type d'utilisateur, personne:
* Visiteur/Anonyme/ Internaute: Identifier les utilisateurs qui n'ont pas un IBAN valide de ceux  qui ont un IBAN valide.
* Visiteur détenteur d'un compte bancaire avec un IBAN valide. 
* Administrateurs: supprimer les comptes utilisateurs dont le IBAN devient invalide suite à la fermeture de leur compte bancaire ou un changement de banque, et qui n'ont pas mis à jour leur IBAN dans la rubrique configuration.


## Identifier les principales fonctionnalités.
* Créer un compte. 
* S'authentifier.
* Réinitialiser le mot de passe.
* Retrouver à la page d'accueil
* Configurer son compte personnel.
* Ajouter un IBAN.
* Modifier un IBAN.
* Consulter la messagerie. 
* Emprunter et choisir la somme d'argent à emprunter.
* Obtenir un résumé de la procédure d'emprunt avant de la valider.
* Consulter le relevé de compte bancaire.
* Connaissance des conditions générale d'utilisation.

# Zoning
# Wireframes
# Site Map

# Charte graphique

*Couleurs:
          * Le vert: symbolisant les recettes et les bénéfices dans le compte bancaire notamment l'argent crédité suite à une demande d'emprunt.
          * L'orangé: Symbolisant la notification du solde restant. c'est avertissement  pour attirer l'attention (perception) de l'utilisateur.
          * Le logo: est situé à gauche dans la barre de navigation. Il est composé d'une couronne: pour signifier que l 'utilisateur de l'application 
            est maitre de la gestion de son compte. La couronne est de couleur verte.
          * Le Nom Banking: en couleur orange pour la perception. Le B en majuscule: afin de mettre l'accent qu'il s'agit d'une application dans le 
            domaine bancaire. le K en majuscule: c'est pour King: symbolisant les utilisateurs de l'application.
            On retrouve 
* Les polices: les  titres en gras et le reste du texte en régular: pour plus d'accessibilité et lisibilité, et permet de s'adresser au plus grand nombre 
  d'utilisateurs et les utilisateurs en situation de handicap
            La police utilisé est : open sans. 
* Tous les liens sont d'une couleur blanche pour un contraste avec l'arrière plan de la nav-bar.
* Le pied de page est désigné par une ligne horizontale et permet de le distinguer du contenue principal. on retrouve les CGU, et le copyright.



                          

                          



