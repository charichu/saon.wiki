Documentation for the characters-service, so far the most important part and core of the app:

# Use Case
CRUD for characters after the JSON import

# API

## /api/characters
### POST
Requires Auth, and JSON input in form of:
{"name":"Alrik", "stats": "Einsamer Wanderer"}

****_**If you use the API to directly post a character you have to stringify the JSON first!**_****


Saves the character with the userId from the request to characters-mongodb
After that publishes the CharacterCreatedEvent

### Get
Gives all characters from the characters-mongodb

## /api/characters/:id
### GET
Response with the character with the given id
### POST
Updates the character with the given id,
Requires Auth and same userId as the "owner" of the character
also requires input in form of:
{"name":"Alrik", "stats": "Einsamer Wanderer"}

Publishes Event CharacterUpdatedEvent


