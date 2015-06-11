### Card
```javascript
 {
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


### Player
The cardIds are stored in the proper locations. 
```javascript
{
  facebookId: String,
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
    damage: Number,
    status: String 
  }],
  active: {
    pokemon: String,
    evolvedFrom: [String],
    tool: String,
    energy: [String],
    damage: Number,
    status: String
  }
}
```

### User
```javascript
{
  facebookId: String,
  email: String,
  name: String
}
```