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
    {
      "id": 2,
      "tokenKey": "blabla",
      "discardAt": null,
      "createdAt": "2021-02-03T11:21:24",
      "playerId": 1
    },
    {
      "id": 3,
      "tokenKey": "jdRgzNOE",
      "discardAt": null,
      "createdAt": "2021-02-04T15:39:16",
      "playerId": 1
    },
    {
      "id": 4,
      "tokenKey": "pl1FVbtlJm0K3cnp",
      "discardAt": null,
      "createdAt": "2021-02-05T13:50:23",
      "playerId": 1
    },
    {
      "id": 5,
      "tokenKey": "gNY3q83UC80xbA6c",
      "discardAt": null,
      "createdAt": "2021-02-05T13:51:11",
      "playerId": 1
    },
    {
      "id": 6,
      "tokenKey": "efiwqhifqwhiqwpqwpojfqwopjqfwjpofqwfwq",
      "discardAt": null,
      "createdAt": "2021-02-05T12:51:44",
      "playerId": 1
    },
    {
      "id": 7,
      "tokenKey": "epiwqjfwejopfqpjofqwqfw",
      "discardAt": null,
      "createdAt": "2021-02-05T12:51:52",
      "playerId": 1
    },
    {
      "id": 8,
      "tokenKey": "QcjFoxasB6ASTIZu",
      "discardAt": null,
      "createdAt": "2021-02-05T13:52:04",
      "playerId": 1
    },
    {
      "id": 9,
      "tokenKey": "hcQqPZ9hsGi2uuFm",
      "discardAt": null,
      "createdAt": "2021-02-05T13:52:06",
      "playerId": 1
    },
    {
      "id": 10,
      "tokenKey": "RSKQQPjoVinOTAqk",
      "discardAt": null,
      "createdAt": "2021-02-05T13:52:46",
      "playerId": 1
    },
    {
      "id": 11,
      "tokenKey": "LTdRdmaDkNa.qrtk",
      "discardAt": null,
      "createdAt": "2021-02-05T13:55:02",
      "playerId": 1
    },
    {
      "id": 12,
      "tokenKey": "q9S-YviYFS6aDnx.",
      "discardAt": null,
      "createdAt": "2021-02-05T13:56:41",
      "playerId": 1
    },
    {
      "id": 13,
      "tokenKey": "cSrDamdaMXJZGT35",
      "discardAt": null,
      "createdAt": "2021-02-05T13:56:59",
      "playerId": 1
    },
    {
      "id": 14,
      "tokenKey": "sNp5jE.37W3dD52u",
      "discardAt": null,
      "createdAt": "2021-02-05T13:57:16",
      "playerId": 1
    },
    {
      "id": 15,
      "tokenKey": "IsxdQYVK94WzQpnI",
      "discardAt": null,
      "createdAt": "2021-02-05T13:57:31",
      "playerId": 1
    },
    {
      "id": 16,
      "tokenKey": "8l6EHLd.",
      "discardAt": null,
      "createdAt": "2021-02-05T19:00:45",
      "playerId": 1
    },
    {
      "id": 17,
      "tokenKey": "CivAemkS",
      "discardAt": null,
      "createdAt": "2021-02-05T19:01:24",
      "playerId": 1
    },
    {
      "id": 18,
      "tokenKey": "BKbN848-",
      "discardAt": null,
      "createdAt": "2021-02-05T19:02:21",
      "playerId": 1
    },
    {
      "id": 19,
      "tokenKey": "QZTQIRtP",
      "discardAt": null,
      "createdAt": "2021-02-05T19:09:00",
      "playerId": 1
    },
    {
      "id": 20,
      "tokenKey": "Ybd.sdtm",
      "discardAt": null,
      "createdAt": "2021-02-05T19:19:09",
      "playerId": 1
    },
    {
      "id": 21,
      "tokenKey": ".NX5zvMb",
      "discardAt": null,
      "createdAt": "2021-02-05T19:20:33",
      "playerId": 1
    },
    {
      "id": 22,
      "tokenKey": "D97XChei",
      "discardAt": null,
      "createdAt": "2021-02-05T19:20:52",
      "playerId": 1
    },
    {
      "id": 23,
      "tokenKey": "KmDY8ZmY",
      "discardAt": null,
      "createdAt": "2021-02-05T19:21:03",
      "playerId": 1
    },
    {
      "id": 24,
      "tokenKey": "OZbtwbe6",
      "discardAt": null,
      "createdAt": "2021-02-05T19:22:46",
      "playerId": 1
    }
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