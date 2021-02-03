# HolyDraw

Application qui reprend le concept du téléphone arabe, en y intégrant du dessin.

Il sera indispensable d'utiliser des Frameworks ainsi qu'une bonne gestion du Flux.
Voici d'où vient notre [inspiration](https://garticphone.com/).

## Table des matières

## Doc technique
### Framework:
 
#### BACKEND
Utilisation de C#.
Création de l'api en suivant [la doc Microsoft](https://docs.microsoft.com/fr-ch/aspnet/core/tutorials/first-web-api?view=aspnetcore-5.0&tabs=visual-studio).

Framework utilisés :
- [Entity Framework](https://docs.microsoft.com/en-us/ef/) - Gestion des données
-

#### FRONTED
Utilisation d'un site web. Il utilisera `React` comme Framework principal.

- [React](https://fr.reactjs.org/) - Base principal
- [react-router-dom](https://reactrouter.com/web/guides/quick-start) - Gère la navigation
- [rsuits](https://rsuitejs.com/) - Interface utilisateur
- [emotion](https://emotion.sh/docs/introduction) - Permet de faire du `CSS` sans `CSS`

### Conception :

## Difficultés rencontrées
* Les Dessins
  * Il faut pouvoir créer des dessins en JavaScript
  * Il faut pouvoir modifier la couleur du style
  * Faire des forms 
  * Stocker le dessin dans le Backend

* Flux de la partie
  * A quel moment on peut dessiner ou écrire
  * Ne pas revoir un dessin / phrase déjà fait dans le flux

* Gestion des utilisateurs
  * Trouver un moyen d'identifier qqn pendant un certain temps
  * solution : surement localstorage

* Lobby Création de la party et paramètres
  * Création du salon (lien de partage)
  * Paramètres, Gestion, administration etc...

* WEbsocket
https://developer.okta.com/blog/2019/11/21/csharp-websockets-tutorial

<img src="https://zupimages.net/up/21/04/nukn.png" alt="schema" width="400" />

## Solutions

## Conclusion

## Annexe :
* [[Journal de travail sprint 1]]
* [[Journal de travail retro 1]]