## Design
Model class for each separate reading object used in the application. Connected to a JSON file for storage.

## Class members

### Properties & Fields
_All properties besides IsReversed can only be initially set, and therefore uses the init keyword_

#### Id
Public guid property for storing a unique ID.

#### UserId
Public guid property for storing the unique ID of the user connected to the reading object.

#### Type
Public **ReadingType** property, specifying the type of reading the object is, i.e. "Four card spread" or a more personal name like "Four lords".

#### Deck
Public **DeckType** to store which deck the card belongs to. Uses the DeckType enum.

#### Cards
Public list of [Card](https://github.com/SunberryBlossom/TheSeer/wiki/Card.cs) objects, to store the cards drawn for the reading.

#### Timestamp
Public DateTime property to store when the reading took place for logging.

#### Question
public string? property for storage of optional question connected to the reading.

### Constructors
The class contains two constructors. One that takes values for each property as method parameters, and one that takes 0 parameters for JSON-deserialization.