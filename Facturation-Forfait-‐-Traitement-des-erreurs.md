❗ pour facturation en Beoogo

# intro
Avant d'envoyer une nouvelle facturation, il faut toujours avoir traité les erreurs dans la facturation précédente. 

Vous pouvez le faire avant le début du mois, mais il y a beaucoup de choses qui changent dans les dossiers chez les mutuelles sur le premier jour du mois. Donc, vous pouvez aussi le faire après le mis à jour des membres. 


## Ouvrir la facturation du dernier mois 
- ![image](https://github.com/KoenLeNoyer/Y/assets/150908102/7d884568-b85a-4a90-b749-c6f48326d0b4) Facturation électronique
- tape sur numéro de la dernière facturation, par exemple ´310´ pour facturation d'octobre 2023. 
- ouvre onglet 'MyCareNet'
— Sélectionne une des Organismes Assureurs, ex: 100. 


# Actions
Pour chaque erreur, il faut choisir une action. Sous `Gestion d'erreurs` > `Actions` il y aura 4 options:

**✔️ accepté**
  - Utilisé rarement ! ce statut est pour les lignes qui n'ont pas d'erreurs. 
  - seulement à utiliser pour erreurs qui n'ont pas "pas d'influence sur la facturation")
  - le forfait ne sera plus facturé

**❌ refusé (a refacturer)**
 - la ligne sera refacturée dans la prochaine facturation

**✖️ refusé (ne pas refacturer)**
- la ligne ne sera pas refacturé
- vous acceptez l'erreur et le forfait ne sera jamais reçu pour cette ligne

*… en attente*
- Erreurs encore à traiter



# Contrôle général (de la fiche patient)
C'est une bonne idée de regarder la fiche patient pour chaque erreur. La description de l'erreur donnée par les mutuelles est souvent cryptique et/ou vague. Mais la méthode suivante permet de trouver pas mal des causes d'erreurs. 

Pour chaque erreur : ouvre la fiche du patient `méthode avancé: ctrl + click gauche sur nom dans la liste des erreurs`

  - sur onglet ![image](https://github.com/KoenLeNoyer/Y/assets/150908102/4b447c23-e6cd-428e-ae6a-f3cfb9e28896) 'gestion administrative' : contrôle si patient encore inscrit dans ta MM. 
  - sur onglet ![image](https://github.com/KoenLeNoyer/Y/assets/150908102/b4111824-60c2-48c0-8564-a9e873d3b560) 'Historique de facturations' : vérifie si mutuelle, CT ou AFF a changé
  - sur onglet ![image](https://github.com/KoenLeNoyer/Y/assets/150908102/db3c3b81-4432-4a3e-a99f-e60c9f38e009) 'Identité' : vérifie si BIS/NISS ou genre n'a pas changé. 
  - sur onglet ![image](https://github.com/KoenLeNoyer/Y/assets/150908102/a5cf9483-40e1-4f0d-ab31-7a8ad8bca00a) 'Historique de l'assurabilité': vérifie si assurabilité est ok et données n'ont pas changé. 

💡 Dans la note administrative et le DSI en Medispring, il y a parfois aussi des infos intéressantes.

# Erreurs bizarres ou cause introuvable
💡 Si vous ne trouvez pas la cause de l'erreur: mets le sur `Gestion d'erreurs` > `Actions` > :x: refusé (à refacturer)

Souvent, il y a des petits bugs et délais chez et entre mutuelles. 

Il y a une chance que le mois après le forfait sera bien accepté. 

Si le dossier est refusé de nouveau le mois après : 
- fait un contrôle général de la fiche patient
- Hospitalisation ou dans autre institution?
- [[Facturation Forfait - contactez les mutuelles]] 

# Changement de donnée
Si la mutuelle, la code titulaire ou le numéro d'affiliation (AFF) a changé: souvent après la mise à jour des membres ou après faire une mise à jour manuellement dans l'onglet historique de l'assurabilité, Beoogo aura déjà les bonnes données et il faut simplement faire `Gestion d'erreurs` > `Actions` > :x: refusé (à refacturer)

# Erreurs
## Changement Code Titulaire (CT) ou Hospitalisation et pas d'influence sur facturation
![image](https://github.com/KoenLeNoyer/Y/assets/150908102/fbc45850-a630-4fbe-9b11-fdf9001bf528)

`Gestion d'erreurs` > `Actions` > ✔️ accepté

## Bénéficiaire non affilié à la MM 
![image](https://github.com/KoenLeNoyer/Y/assets/150908102/66b35054-4400-4c5c-b558-1f90fd8df4dc)

Cette erreur peut être bcp des choses, fait un contrôle général de la fiche du patient 

causes possibles 👍  changement de mutuelle (mais flux pas encore migré), transfert vers autre MM, désabonnement, non-en-ordre, dossier (temporairement clôturé)

## Code sexe bénéficiaire inconnu
![image](https://github.com/KoenLeNoyer/Y/assets/150908102/474ecc48-0b66-45e6-aa8f-40351d9ee313)

La mutuelle s'intéresse seulement au genre officiel sur la carte d'identité. Change le sexe en Beoogo vers le sexe officiel. En Medispring, le patient peut avoir un autre genre, mais soyez attentive qu'avec chaque synchronisation des données de Medispring vers Beoogo cette erreur va se reproduire.  

Change le sexe vers le sexe officiel en Beoogo et `Gestion d'erreurs` > `Actions` > :x: refusé (à refacturer)

## Nombre d'unités maximum de prestation dépassé pendant la période facturée
![image](https://github.com/KoenLeNoyer/Y/assets/150908102/c1137493-c371-40d7-9a2b-bcee86bf9e92)

Cela veut dire qu'ils ont déjà payé un forfait pour ce patient: Transfert vers autre MM? Double facturation? 

## (Pseudo-)code nomenclature non autorisé 
Patient ne peut pas être inscrit au forfait. 

C'est le cas pour des gens avec code titulaire (CT) 180/307 = mutuelle avec carte europeene. Ne peuvent pas s'inscrire au forfait. 
Il y a des autres raisons! 

## Bénéficiaire hospitalisé à la date première prestation effectuée

erreur pour M, K et I: 
je refacture chaque mois deux fois, si c'est refusé 2e fois je laisse tomber. 
Mais il y a une règle sur quand on peut facturer et pas. à rechercher. 

erreur pour K et/ou I:
Personne en MRS ou MRPA?? alors une partie sera refusé, une partie acceptée : regarde dans les détails d'erreurs si c'est pour

## Transfert vers autre MM
- Contrôlez date début forfait dans l'autre MM sur onglet `gestion administrative`
- Désabonne manuellement en Beoogo: ajoute date fin forfait avec 🖍️ 
- Désactive le dossier en Medispring

## Désabonné au guichet de la mutuelle
## Flux d'inscription pas migré entre mutuelles
## Non en ordre
## Plus inscrit au MM (raisons mistérieuses)
## Hospitalistion


