 Assume that `{"card"}` is really something in this format:
```json
{
  "name":"Fairy Energy (XY)",
  "set":"XY",
  "imageFile":"XY_140",
  "set #":"#140",
  "type":"",
  "stage":"Energy",
  "hP":"",
  "weakness":"",
  "resistance":"",
  "retreatCost":"",
  "rarity":"Energy",
  "text":"",
  "owner": "kristenmills"
}
```

There also might be additional results added later on

```json
{
  "player": {
    "username": "kristenmills",
    "deck": "Name of deck",
    "discard": [{"card"}, {"card"}],
    "draw": [{"card"}, {"card"}],
    "hand": [{"card"}, {"card"}],
    "prizes": [{"card"}, {"card"}],
    "stadium": {"card"},
    "theLostZone": [{"card"}, {"card"}],
    "bench": [{ 
      "pokemon": {"card"},
      "evolvedFrom": [{"card"}, {"card"}],
      "tool": {"card"},
      "energy": [{"card"}, {"card"}],
      "damage": 0,
      "status": null
    }], 
    "active": { 
      "pokemon": {"card"},
      "evolvedFrom": [{"card"}, {"card"}],
      "tool": {"card"},
      "energy": [{"card"}, {"card"}],
      "damage": 0,
      "status": null
    }
  },
  "opponent": {
    "username": "ethanjurman",
    "deck": "Name of deck",
    "discard": [{"card"}, {"card"}],
    "stadium": null,
    "theLostZone": [{"card"}, {"card"}],
    "bench": [{ 
      "pokemon": {"card"},
      "evolvedFrom": [{"card"}, {"card"}],
      "tool": {"card"},
      "energy": [{"card"}, {"card"}],
      "damage": 0,
      "status": null
    }], 
    "active": { 
      "pokemon": {"card"},
      "evolvedFrom": [{"card"}, {"card"}],
      "tool": {"card"},
      "energy": [{"card"}, {"card"}],
      "damage": 0,
      "status": null
    }
  },

  "results": {
    "winner": "kristenmills"
  }
}
```