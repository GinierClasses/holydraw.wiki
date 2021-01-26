## Création de la branche

#### Nom

`T<id_du_ticket>_my-exemple-branch`

Ex : 
- T3_add-react-app
- T4_create-csharp-api

#### Commandes

`git checkout -b "nom-de-la-branch"`

#### Commande pour push sur le repo

`git push --set-upstream origin "nom-de-la-branche"`

## Pull Request

Créer la PR avec **tout le monde** en Reviewer.

**La PR doit pointer sur la branche du SPRINT** qui ont le nom "sprint-1" / "sprint-2" etc...

Mettre une brève description ainsi que les labels qui correspondent.

### Indiquer l'issue linkée

Dans la description, il te faut ajouter `RESOLVE #<id_de_l'issue>` afin de savoir quelle est l'issue de ta branche et que github la mette automatiquement en "Review"

## Merge

Pour merger une PR, il faudra **2 review approve** minimum.
