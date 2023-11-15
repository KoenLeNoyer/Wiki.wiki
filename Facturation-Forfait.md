❗ manuel pour la facturation en [Beoogo](https://www.beoogo.com)

# Etapes

## A. Traitement des erreurs (refus)
Avant d'envoyer une nouvelle facturation, il faut toujours avoir traité les erreurs dans la facturation précédente. Vous pouvez le faire avant le début du mois, mais il y a beaucoup de choses qui changent dans les dossiers chez les mutuelles sur le premier jour du mois. Donc, vous pouvez aussi le faire après le mis à jour des membres. Souvent des dossiers seront dans les erreurs et le retour des mis à jour des membres. 

[[Facturation Forfait: Traitement des erreurs (refus)]]



## B. mis à jour des membres
Au début du mois, nous allons synchroniser les données d'assurabilité (mutuelle, AFF, code titulaire etc) de MyCareNet vers Beoogo. Cela va fortement diminuer le nombre de refus dans la prochaine facturation. Sinon, chaque patient qui changeait de mutuelle ou même seulement code titulaire serait refusé.

**Les données sont téléchargées de MyCareNet vers Beoogo et le résultat se retrouve dans l'onglet 'historique de l'assurabilité'.** Si les données sont différentes qu'avant, une nouvelle ligne y est ajoutée. 

La synchronisation est lente pour protéger les serveurs du MyCareNet contre une surcharge au début de chaque mois. 

### Initialiser

Dans Beoogo:
* Tapez sur la petite valise (gestion administrative).
* Si une fiche d'un patient est ouvert, fermez-le.
* Dans le menu a gauche > Mis a jour des membres
* tapez sur ![image](https://github.com/KoenLeNoyer/Y/assets/150908102/4875f253-1f92-45fc-9973-de54fecea93a)
* Dans la fenêtre "Demarrer une nouvelle mis à jour" > tapez immédiatement sur `Créer`
* :exclamation: la synchronisation prends 36 heures! Donc revenez plus tard! 

### traiter le retour
* après +-36 heures, la synchronisation sera fini:  
![image](https://github.com/KoenLeNoyer/Y/assets/150908102/1adb666e-4fd3-4cf9-9f8e-f0997c5343b4)

* il y a plusieurs catégories de réponses:
![image](https://github.com/KoenLeNoyer/Y/assets/150908102/293291d1-eddd-4c98-98fc-ca6baa8222b8)
  - **Déces**
    * informer le médecin traitant
    * à désactiver en Medispring
    * changer date fin forfait avec 🖍️ en Beoogo
  - **nouvellement en ordre** 
    * changer Note Admin dans Medispring
    * renouvèle l'historique d'Assurabilité en Beoogo (la mis à jour des membres rénouvelle pas des anciens lignes dans l'historique, mais ils ont souvant changé. 
  - **nouvellement non-en-ordre**
    * ajoute Note Admin 'NEO + date début NEO'
    * suivez [[procédure NEO]] (donc au minimum un coup de tel)





## C. regarder historique des dossiers suspense

## D. envoyer la nouvelle facturation
