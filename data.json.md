- queueEmbedId
> - the id of the queue embed

- duoRankList - unratedList
> - the list of all the queue that people are queueing

- vcInvite
> - people who are invited to join custom vc

- customLobby
> - all the active custom vc lobby that are in the server at the moment

- playerList
> - list of all the players info

```
{
  "queueEmbedId": "0123456789876543210",
  "duoRankList": [],
  "trioRankList": [],
  "fiveStackRankList": [],
  "oneVoneList": [],
  "tenMansList": [],
  "unratedList": [],
  "vcInvite": [],
  "customLobby": [
    {
      "textChannelName": "ABCDE#1234 vs ABCDE#1234's lobby",
      "voiceChannelName": "ABCDE#1234 vs ABCDE#1234's vc",
      "type": "1v1",
      "region": "sea",
      "playersList": [
        {
          "id": "123456789876543210",
          "tag": "ABCDE#1234",
          "region": "sea",
          "rank": "S1",
          "riotId": "XXX"
        },
        {
          "id": "123456789876543210",
          "tag": "ABCDE#1234",
          "region": "sea",
          "rank": "S1",
          "riotId": "XXX"
        }
      ]
    }
  ],
  "playerList": [
    {
      "id": "123456789876543210",
      "tag": "ABCDE#1234",
      "region": "sea",
      "rank": "S1",
      "riotId": "XXX"
    }
  ]
}
```
