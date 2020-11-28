Documentation for the characters-service, so far the most important part and core of the app:

# Use Case
CRUD for characters after the JSON import

# API

## /api/characters
### POST
Requires Auth, and JSON input in form of:
{"name":"Alrik", "stats": "Einsamer Wanderer"}


****_**If you use the API to directly post a character you have to stringify the JSON first!
 ALSO IMPORTANT NOTE: the JSON within stats needs to be an actual optolith export. It is sensitive for the structure!**_****

Saves the character with the userId from the request to characters-mongodb
After that publishes the CharacterCreatedEvent

### Get
Gives all characters from the characters-mongodb

## /api/characters/:id
### GET
Response with the character with the given id

The GET API now gets steady updates. The exposing data is NOT the same which is actually in the DB. There are dynamic values and it is presented in a slightly different way to make it easier to adopt in a frontend.

* Combat Skills (no difference between melee and range though), 
* Weapons (All details and dynamic AT/PA/TP), 
* Armor ( only core rules), 
* Skills (only name + TaW)
* Some Metadata
* * Race, Culture, Exp, Name, Ids, Socialstatus
* BaseStats
* * LeP, AsP, KaP, Ini, Speed, Spirit, Toughness
* * DISCLAIMER: BaseStats DO NOT INCLUDE ADVTANGES/DISADVANTAGES YET


### PUT
Updates the character with the given id,
Requires Auth and same userId as the "owner" of the character
also requires input in form of:
{"name":"Alrik", "stats": "Einsamer Wanderer"}

Publishes Event CharacterUpdatedEvent


