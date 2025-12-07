# Enum files
There are as of writing three separate enum files. The reasoning behind having enums in separate files is to make it easier to look through after a specific key-value pair if necessary.

## CardSuit.cs
Enum for whatever suit a card might be assigned i.e. Major Arcana, the minor arcana suits (Wands, Rings instead of pentacles because I personally find pentacles rather cringe, and Swords. As more decks might be added to the application, more suits might become a part of this enum.

## DeckType.cs
Enum to specify which deck a deck is, i.e. Tarot, Oracle, Angel cards etc.

## SpreadType.cs
Enum to specify what type of spread category a spread is, i.e. four card spread, three card spread etc.