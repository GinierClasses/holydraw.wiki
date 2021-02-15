# HolyDraw 👨‍🎨

Application qui reprend le concept du téléphone arabe, en y intégrant du dessin 🎨.

Il sera indispensable d'utiliser des Frameworks ainsi qu'une bonne gestion du Flux.
Voici d'où vient notre [inspiration](https://garticphone.com/).

## Table des matières 🧾

* Doc Technique
* Difficultés rencontrées
* Solutions
* Conclusion
* Annexe

## Doc technique 💻

### Framework:
 
#### BACKEND 
Utilisation de C#.
Création de l'api en suivant [la doc Microsoft](https://docs.microsoft.com/fr-ch/aspnet/core/tutorials/first-web-api?view=aspnetcore-5.0&tabs=visual-studio).

Framework : 
- [Entity Framework](https://docs.microsoft.com/en-us/ef/) - Gestion des données
- [newtonsoft](https://www.newtonsoft.com/json) - Sérialisation des JSON
- [mySqlC#](https://dev.mysql.com/doc/connector-net/en/connector-net-entityframework-core-example.html) - Connection MySql - Entity Framework

#### FRONTED
Utilisation d'un site web. Il utilisera `React` comme Framework principal.

- [React](https://fr.reactjs.org/) - Base principal
- [react-router-dom](https://reactrouter.com/web/guides/quick-start) - Gère la navigation
- [rsuits](https://rsuitejs.com/) - Interface utilisateur
- [emotion](https://emotion.sh/docs/introduction) - Permet de faire du `CSS` sans `CSS`

### Conception 💡

* Création de la DB ainsi que du schéma de l'app [[BDD and FLUX Schema drawio]]

## Difficultés rencontrées ⚔

* Lier la DB au C# 🔗
* Gérer les websockets 
* Gérer la sérialisations des objects en JSON 

## Solutions 🔨

* Utilisation des [connecteurs - EntityFramework CodeFirst](https://dev.mysql.com/doc/connector-net/en/connector-net-entityframework-core-example.html)
* Utilisation des Websocket intégrés dans .NETCORE
* Utilisation de la lib [JSON](https://www.newtonsoft.com/json)

## Conclusion 🔚

Pour un premier sprint, il a été productif malgré les problèmes d'environnement rencontrés.
La cohésion de l'équipe était très bonne, tout le monde a participé à son rythme, la communication s'est faite sans problème.

## Annexes :
* [[Journal de travail sprint 1]]
* [[Journal de travail retro 1]]
* Velocité [Story point](https://docs.google.com/spreadsheets/d/136NMh6KzaPNEnnRcrg0ePE6v1GuflSxzlXknB09pG4M/edit?usp=sharing)