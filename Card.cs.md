## Design
Model class for each separate card object used in the application. Connected to a JSON file for storage.

## Class members

### Properties & Fields
_All properties besides IsReversed can only be initially set, and therefore uses the init keyword_

#### Id
Public int property for storing a unique ID.

#### Name
Public required string property to store the name of the card, i.e. "The Fool" or "4th of wands".

#### Deck
Public **DeckType** to store which deck the card belongs to. Uses the DeckType enum.

#### Suit
Public **CardSuit** to store which suit the card belongs to, i.e. wands, swords, major arcana etc. Uses the CardSuit enum.

#### UprightMeaning & ReversedMeaning
Two required strings to store the meaning and interpretation of a card's position.

#### IsReversed
public bool where true equals reversed positioning and false the opposite. Initially set to false.

### Constructors
The class contains two constructors. One that takes values for each property as method parameters, and one that takes 0 parameters for JSON-deserialization.

### Methods
#### GetMeaning()
Public method that returns a string: Returns the meaning of the card based on the state of IsReversed bool.

#### SetUpright() & SetReversed()
Setter methods that sets the IsReversed bool accoringly to their method names.