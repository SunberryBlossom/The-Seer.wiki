## Design
Model class for each separate spread object used in the application.

## Class members

### Properties & Fields

#### Type
Public **SpreadType** property to store what type the spread is.

#### Deck
Public **DeckType** property to store what type of deck the spread could be read in.

#### CardCount
Public int for the amount of cards should be drawn in the spread.

#### Name
Public string property to store the name of the type of spread. Should mirror the value of SpreadType most of the times, but could also have a personalized name.

#### Description
Public string to store description of the spread, in order to help the user choose whether this is the spread they want or not.

#### Positions
A ReadOnlyCollection of SpreadPosition record objects.

### Constructors
The class contains one constructor, using constructor injection.

### Methods
#### ToString()
override version of ToString() in order to present information about the spread in a readable manner

## Extras
### SpreadPosition
A record storing the index of a pulled card within the spread, the position's name and its meaning.