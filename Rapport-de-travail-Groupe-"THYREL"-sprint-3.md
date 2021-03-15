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

* faire des tests pour les controllers
* start session : connexion aux websocket (alex)
* album player list : scrollbar horizontale (alex)
* firefox n'affichait pas correctement les composants
* comprendre le process après la réception du websocket depuis le backend au frontend (luca)

## Solutions 🔨

* création homemade pour fake le websocketHandler
* analyse plus approfondie du code (alex)
* trouver les variables nécessaires pour la barre horizontale (alex)
* comparaison avec google chrome (éléments manquants)
* poser des questions à l'équipe après les essais (luca)

## Conclusion 🔚

Pour un premier sprint, il a été productif malgré les problèmes d'environnement rencontrés.
La cohésion de l'équipe était très bonne, tout le monde a participé à son rythme, la communication s'est faite sans problème.

## Annexes 
* [[RETRO 3]]
* [[REVIEW 3]]
* Velocité [Story point](https://docs.google.com/spreadsheets/d/136NMh6KzaPNEnnRcrg0ePE6v1GuflSxzlXknB09pG4M/edit?usp=sharing)