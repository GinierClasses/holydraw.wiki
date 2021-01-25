## Création de la branche

#### Nom

`T<id_du_ticket>_my-exemple-branch`

Ex : 
- T3_add-react-app
- T4_create-csharp-api

#### Command

`git checkout -b "nom-de-la-branch"`

#### Commande pour push sur le repo

`git push --set-upstream origin "nom-de-la-branche"`

## Pull Request

Crée la PR avec tous le monde en Reviewer.

**La PR doit pointé sur la branche du SPRINT** qui ont le nom "sprint-1" / "sprint-2" etc...

Mettre une brev description ainsi que les labels qui correspondent.

### Indiqué l'issue linké

Dans la description, il te faut ajouter `RESOLVE #<id_de_l'issue>` afin de savoir qu'elle est l'issue de ta branche et que github la mette automatiquement en "Review"

## Merge

Pour merger une PR, il faudra **2 review approve** minimume.
