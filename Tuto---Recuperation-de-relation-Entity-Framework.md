Voici comment s'écrit un controller qui return un `Player` JSON :
```cs
public async Task<ActionResult<Player>> Get()
{
    return new Player(...)
}
``` 


Si vous voulez récupéré un `Player` avec la `Room` associé (0,1 => 0,1) :
```cs
tc._holyDrawDbContext.Player.Include(t => t.Room).Include(t => t.Tokens).OrderBy(t => t.Id).Last();
```
```json
{
  "id": 1,
  "username": "LapouilleLafripouille",
  "avatarUrl": "Https://www.urldeouf.com",
  "isOwner": false,
  "disableAt": null,
  "createdAt": "2021-02-03T09:32:54",
  "roomId": 1,
  "room": {
    "id": 1,
    "identifier": "AJSHAIAIO290392JIJSOAjJ\"*\"*",
    "finishAt": null,
    "createdAt": "2021-02-03T09:31:26",
    "sessions": null,
    "players": []
  },
  "tokens": null,
  "albumSentences": null,
  "createdSentences": null,
  "albumDrawings": null,
  "createdDrawings": null
}
```

Et si vous voulez y rajouter ses `Token` associé ainsi que ça `Room` : 
```cs
var x = tc._holyDrawDbContext.Player.Include(p => t.Room).Include(p => p.Tokens).Find(p => p.Id == id)
```
=
```json
{
  "id": 1,
  "username": "LapouilleLafripouille",
  "avatarUrl": "Https://www.urldeouf.com",
  "isOwner": false,
  "disableAt": null,
  "createdAt": "2021-02-03T09:32:54",
  "roomId": 1,
  "room": {
    "id": 1,
    "identifier": "AJSHAIAIO290392JIJSOAjJ\"*\"*",
    "finishAt": null,
    "createdAt": "2021-02-03T09:31:26",
    "sessions": null,
    "players": []
  },
  "tokens": [
    {
      "id": null,
      "tokenKey": "3IKRBUpv",
      "discardAt": null,
      "createdAt": "2021-02-05T19:23:42.851503+01:00",
      "playerId": 1
    },
    {
      "id": 25,
      "tokenKey": "fO2-LuDw",
      "discardAt": null,
      "createdAt": "2021-02-05T19:23:43",
      "playerId": 1
    },
    {
      "id": 1,
      "tokenKey": "TOK::AJ323NANJ::AJJAJ",
      "discardAt": null,
      "createdAt": "2021-02-03T09:34:52",
      "playerId": 1
    },
  ],
  "albumSentences": null,
  "createdSentences": null,
  "albumDrawings": null,
  "createdDrawings": null
}
```

Et si par exemple vous voulez en + récupéré `Players` de la `Room` : 

```cs
tc._holyDrawDbContext.Player.Include(t => t.Room).Include(t => t.Tokens).Include(t => t.Room.Players).OrderBy(t => t.Id).Last();
```