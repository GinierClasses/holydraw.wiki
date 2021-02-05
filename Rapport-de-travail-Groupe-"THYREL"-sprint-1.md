# HolyDraw

Application qui reprend le concept du téléphone arabe, en y intégrant du dessin.

Il sera indispensable d'utiliser des Frameworks ainsi qu'une bonne gestion du Flux.
Voici d'où vient notre [inspiration](https://garticphone.com/).

## Table des matières

* Doc Technique
* Difficulté rencontrée
* Solutions
* Conclusions
* Annexe

## Doc technique

### Framework:
 
#### BACKEND
Utilisation de C#.
Création de l'api en suivant [la doc Microsoft](https://docs.microsoft.com/fr-ch/aspnet/core/tutorials/first-web-api?view=aspnetcore-5.0&tabs=visual-studio).

Framework : 
- [Entity Framework](https://docs.microsoft.com/en-us/ef/) - Gestion des données
- [newtonsoft](https://www.newtonsoft.com/json) - Séréalisation des JSON
- [mySqlC#](https://dev.mysql.com/doc/connector-net/en/connector-net-entityframework-core-example.html) - Connection MySql - Entity Framework

#### FRONTED
Utilisation d'un site web. Il utilisera `React` comme Framework principal.

- [React](https://fr.reactjs.org/) - Base principal
- [react-router-dom](https://reactrouter.com/web/guides/quick-start) - Gère la navigation
- [rsuits](https://rsuitejs.com/) - Interface utilisateur
- [emotion](https://emotion.sh/docs/introduction) - Permet de faire du `CSS` sans `CSS`

### Conception :

## Difficultés rencontrées

* Liée la DB au C#
* Gérés les websockets
* Gérés la séréalisation des objects en JSON

## Solutions

* Utilisation de la Lib https://dev.mysql.com/doc/connector-net/en/connector-net-entityframework-core-example.html
* Utilisation des Websocket intégré dans .NETCORE
* Utilisation de la lib https://www.newtonsoft.com/json

## Conclusion

## Annexe :
* [[Journal de travail sprint 1]]
* [[Journal de travail retro 1]]