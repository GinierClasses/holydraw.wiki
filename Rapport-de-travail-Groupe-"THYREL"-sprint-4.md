# HolyDraw 👨‍🎨

Application qui reprend le concept du téléphone arabe, en y intégrant du dessin 🎨.

Il sera indispensable d'utiliser des Frameworks ainsi qu'une bonne gestion du Flux.
Voici d'où vient notre [inspiration](https://garticphone.com/).

## Objectif

* Crée le composant du dessin
* Faire la step : écrire une phrase, désiner la phrase
* Faire des design mobile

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
- [Entity Framework](https://docs.microsoft.com/en-us/ef/) - Gestion des données, permet de communiquer avec la BD via LinQ avec des relations définit.
- [newtonsoft](https://www.newtonsoft.com/json) - Sérialisation des JSON, permet d'évité les boucles infini et offre une meilleur options de formattage (lowercase).
- [Pomelo](https://github.com/PomeloFoundation/Pomelo.EntityFrameworkCore.MySql) - Connection à la BDD MySql, s'ajoute à Entity Framework et lui permet d'envoyé des requêtes pour du MySQL.

#### FRONTED
Utilisation d'un site web. Il utilisera `React` comme Framework principal.

- [React](https://fr.reactjs.org/) - Permet de crée des interface interactive, offre de nombreuse possibilité pour géré les données et faire réagir l'interface en fonction de celle-ci.
- [react-router-dom](https://reactrouter.com/web/guides/quick-start) - Permet de crée une "Fake navigation" interne à l'App react en évitant de crée plusieurs fichier HTML.
- [rsuits](https://rsuitejs.com/) - Library de Styles qui offre des styles prédéfinit
- [emotion](https://emotion.sh/docs/introduction) - Permet de faire du `CSS` sans fichier `CSS` dans nos composant `React`.

### Conception 💡

* Création de la DB ainsi que du schéma de l'app [[BDD and FLUX Schema drawio]]

## Difficultés rencontrées ⚔

* 

## Solutions 🔨

* 

## Conclusion 🔚

Le sprint à été productif.
On commence à travaillé sur du concret ce qui donne de la motivation.
Une rétro top faite en classe qui à motivé les troupes.

## Annexes 
* [[RETRO 3]]
* [[REVIEW 3]]
* Velocité [Story point](https://docs.google.com/spreadsheets/d/136NMh6KzaPNEnnRcrg0ePE6v1GuflSxzlXknB09pG4M/edit?usp=sharing)