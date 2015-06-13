### Card
```javascript
 {
  id: String,
  name: String,
  set: String,
  imageFile: String,
  number: Integer,
  type: String,
  stage: String,
  hp: Integer,
  weakness: {
    type: String,
    operator: String,
    amount: Integer
  },
  resistance: {
    type: String,
    operator: String,
    amount: Integer
  },
  retreatCost: Integer,
  text: String, //If we can come up with a good way to parse it, this will be different
  deckId: String
}
```

### Deck
```javascript
{
  id: String,
  name: String,
  userId: String,
  cards: [{
    cardId: String,
    quantity: Integer
  }]
}
```

### Game
```javascript
{
  id: String,
  results: {
    winner: String
  }
}
```

### Player
Most of those strings are `card ids` 
```javascript
{
  id: String,
  userId: String,
  gameId: String,
  deckId: String,
  discard: [String],
  draw: [String],
  hand: [String],
  prizes: [String],
  stadium: String,
  theLostZone: [String],
  bench: [{
    pokemon: String,
    evolvedFrom: [String],
    tool: String,
    energy: [String],
    damage: Integer,
    status: String 
  }],
  active: {
    pokemon: String,
    evolvedFrom: [String],
    tool: String,
    energy: [String],
    damage: Integer,
    status: String
  }
}
```

### User
```javascript
{
  id: String,
  facebookId: String,
  email: String,
  name: String
}
```