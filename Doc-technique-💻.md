
# Doc technique 💻

## Framework:
 
### BACKEND 
Utilisation de C#.
Création de l'api en suivant [la doc Microsoft](https://docs.microsoft.com/fr-ch/aspnet/core/tutorials/first-web-api?view=aspnetcore-5.0&tabs=visual-studio).

Framework : 
- [Entity Framework](https://docs.microsoft.com/en-us/ef/) - Gestion des données, permet de communiquer avec la BD via LinQ avec des relations définit.
- [newtonsoft](https://www.newtonsoft.com/json) - Sérialisation des JSON, permet d'évité les boucles infini et offre une meilleur options de formattage (lowercase).
- [Pomelo](https://github.com/PomeloFoundation/Pomelo.EntityFrameworkCore.MySql) - Connection à la BDD MySql, s'ajoute à Entity Framework et lui permet d'envoyé des requêtes pour du MySQL.

### FRONTED
Utilisation d'un site web. Il utilisera `React` comme Framework principal.

- [React](https://fr.reactjs.org/) - Permet de crée des interface interactive, offre de nombreuse possibilité pour géré les données et faire réagir l'interface en fonction de celle-ci.
- [react-router-dom](https://reactrouter.com/web/guides/quick-start) - Permet de crée une "Fake navigation" interne à l'App react en évitant de crée plusieurs fichier HTML.
- [Material-UI](https://material-ui.com/) - Library de style qui offre une multitude de composant. Permet de géré le theme de l'application et tous les styles.

### Conception 💡

* Création de la DB ainsi que du schéma de l'app [[BDD and FLUX Schema drawio]]
* [DESIGN : Maquette du projet](https://www.figma.com/file/XG2uEP574tKlwZJa3wYTvc/Screens?node-id=0%3A1)
