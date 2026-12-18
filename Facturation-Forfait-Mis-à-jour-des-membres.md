
# Mise à jour des membres (MDA)
**Au début du mois**, nous allons synchroniser les données d'assurabilité (mutuelle, AFF, code titulaire etc) de MyCareNet vers Beoogo. Cela va fortement diminuer le nombre de refus / taux d'erreur dans la prochaine facturation. Sinon, chaque patient qui changeait de mutuelle ou même seulement change code titulaire serait refusé.

**Traitez le retour de le MDA avant d'envoyer une nouvelle facturation!** Si vous essayez de créer une nouvelle facturation sans faire une MDA, Beoogo te donnera un avertissement. 

Les données sont téléchargées de MyCareNet vers Beoogo et le résultat se retrouve dans l'onglet 'historique de l'assurabilité'. Si les données sont différentes qu'avant, une nouvelle ligne y est ajoutée. 

La synchronisation est lente pour protéger les serveurs du MyCareNet contre une surcharge au début de chaque mois. 

Garder en tête d'aussi faire les changements nécessaires en Medispring (désactiver dossiers, laisser une note administrative etc). 

## Initialiser

Dans Beoogo:
* Tapez sur la petite valise (gestion administrative).
* Si une fiche d'un patient est ouvert, fermez-le.
* Dans le menu a gauche > Mis a jour des membres
* tapez sur ![image](https://github.com/KoenLeNoyer/Y/assets/150908102/4875f253-1f92-45fc-9973-de54fecea93a)
* Dans la fenêtre "Demarrer une nouvelle mis à jour" > tapez immédiatement sur `Créer`
* :exclamation: la synchronisation prends 36 heures! Donc revenez plus tard! 

## traiter le retour
* après +-36 heures, la synchronisation sera fini:  
![image](https://github.com/KoenLeNoyer/Y/assets/150908102/1adb666e-4fd3-4cf9-9f8e-f0997c5343b4)


* il y a plusieurs catégories de réponses:
![image](https://github.com/KoenLeNoyer/Y/assets/150908102/293291d1-eddd-4c98-98fc-ca6baa8222b8)
L'interface marche un peu contre-intuitive, comme des filtres : si tu cliques sur deux catégories, il faut que le patient est dans les deux catégories. Il faut donc souvent d'abord _dé-clicker_ la catégorie précédent avant de continuer au nouvelle catégorie. 


## catégories d'erreurs 
en ordre d'importance:
- **Déces**
    * informer le médecin traitant
    * à désactiver en Medispring + note administrative ('Décédé + date')
    * changer date fin forfait avec 🖍️ en Beoogo avec remarque 'Décédé'
- **Changement MM**
    * très important de les traiter ! sinon reste comme 'inscrit au forfait' chez nous, tant qu'ils sont plus. Et ça augmentera le taux d'erreurs.    
    * ouvrir dossier en Beoogo: 
        * check les donners chez mutuelle. Si inscrit dans une autre maison médicale:
        * changer date fin forfait avec 🖍️ en Beoogo
        * **désactiver** le dossier en Medispring: 'changé de médecin', ajoute 'Transfert vers MM xx (date)' dans la note administrative.
- **nouvellement en ordre** 
    * dans l'onglet de l'historique de l'assurabilité il aura une nouvelle ligne avec un code titulaire qui n'est pas 000/000.
    * changer Note Admin dans Medispring
    * **renouvèle l'historique d'Assurabilité** en Beoogo (la mis à jour des membres ne renouvelle pas des anciennes lignes dans l'historique, mais ils ont souvent changé. Cette petite action peut nous gagner bcp si le patient c'est mis en ordre dans une période défini dans le passé. 
- **nouvellement non-en-ordre**
    * dans l'onglet de l'historique de l'assurabilité il aura une nouvelle ligne avec code titulaire 000/000
    * ajoute Note Admin 'NEO + date début NEO'
    * suivez [[procédure NEO]] (au minimum **fait un coup de tel** au patient tout de suite, la moitié des NEO sont des problèmes administratifs ou c'est important de ne pas laisser trainer. L'autre moitié est plutôt liée aux problèmes financiers et du statut de résidence)
- **forfait non-confirmé**
    * souvant des bugs, mais si patient re-apparait dans cette catégorie pendant plusieurs mois, il faut investiguer. 
    * parfois des simples désabonnements et transferts qui apparaissent aussi dans les autres catégories comme 'changement MM'
- **erreurs**
    * ce sont les dossiers pour la quelle la mutuelle n'a pas répondu. C'est normal qu'il y a toujours une dixaine. Souvant des dossiers en plein migration entre mutuelle etc. 
    * vous pouvez regarder l'historique de la facturation du forfait dans les dossiers individuelle: si c'est refusé déjà plusieurs mois, contactez la mutuelle pour investiguer le dossier. 
    * s'il y a plus que 20-30 cela veut dire qu'il y une mutuelle qui n'a pas répondu. Souvent le 300 et 306 ne répondent pas, il y donc >900 erreurs. La solution est de refaire le MDA. Mais il y a des mois ou les socialistes ne répondent pas du tout, même après trois tentatives. Alors vous n'avez pas les derniers données de la mutuelle dans les dossiers et le taux d'erreur dans la facturation sera légèrement plus haut. rien à faire. 