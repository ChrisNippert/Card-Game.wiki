#Card System
The card system in this game is based on some JSON files that sore the card data.
Decks are created by a constructor.

# Adding a card
To add cards, just go to the ``masterDeck.json`` file and add some.

## Example card:
```
{
  "name": "Knight",
  "type": 0,
  "mana": 2,
  "atk": 2,
  "hp": 2,
  "desc": "This is a knight of knightville"
}
```
## Example ``masterDeck.json``:
```
{
  "cards": 
  [
    {
      "name": "Knight",
      "type": 0,
      "mana": 2,
      "atk": 2,
      "hp": 2,
      "desc": "This is a knight of knightville"
    }
  ]
}
```
## Example ``masterDeck.json`` with multiple cards:
```
{
  "cards": 
  [
    {
      "name": "Knight",
      "type": 0,
      "mana": 2,
      "atk": 2,
      "hp": 2,
      "desc": "This is a knight of knightville"
    },
    {
      "name": "Hunter",
      "type": 1,
      "mana": 2,
      "atk": 2,
      "hp": 3,
      "desc": "This is a hunter of hunterville"
    }
  ]
}
```

# Creating a deck
To create a deck, go to ``cardDecks.json``.
## Example deck:
```
"Human": 
{
    "cards": 
    [
	{
	    "name": "Knight",
	    "type": 0,
	    "mana": 2,
	    "atk": 2,
	    "hp": 2,
	    "desc": "Knight"
        }
    ]
}
```
## Example ``cardDecks.json``:
```
{
    "Human": 
    {
        "cards": 
        [
	    {
	        "name": "Knight",
	        "type": 0,
	        "mana": 2,
	        "atk": 2,
	        "hp": 2,
	        "desc": "Knight"
            }
        ]
    }
}
```
## Example ``cardDecks.json`` with multiple decks:
```
{
    "Human": 
    {
        "cards": 
        [
	    {
	        "name": "Knight",
	        "type": 0,
	        "mana": 2,
	        "atk": 2,
	        "hp": 2,
	        "desc": "Knight"
            }
        ]
    }
    "Undead": 
    {
        "cards": 
        [
	    {
	        "name": "Zombie",
	        "type": 9,
	        "mana": 2,
	        "atk": 2,
	        "hp": 2,
	        "desc": "Zombie"
            }
        ]
    }
}
```
# Validating JSON
Paste your json into this site and validate it so that there are no errors: https://jsonlint.com/

