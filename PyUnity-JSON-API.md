# Python-Unity JSON API

This documents the versions of the Python-Unity JSON API

## v2022.07.26.0000.2p

### v2022.07.26.0000.2p Changeset

+ Uses server-generated UUID for each client; client must include UUID in messages after registration

### Error Messaging

This is a general-purpose error response message

#### Error Message Response
```json
{
    "apiVersion": "v2022.07.26.0000.2p",
    "context": <str>,    // same context as invalid request
    "gameID": <int>,    // python memory id of game object in game server
    "error": {
        "message": <str>    // error message
    }
}
```

### Player Registration

This request-response enables a connected player client to register in one of the player slots of the game

#### Request
```json
{
    "apiVersion": "v2022.07.26.0000.2p",
    "context": "playerRegistration",    // same context as invalid request
    "playerAlias": <str>,             // user-select name for their in-game avatar
}
```

#### Response

if a player slot is available, the server will respond with the following message, otherwise it will send an error

```json
{
    "apiVersion": "v2022.07.26.0000.2p",
    "context": "playerRegistration",    // same context as invalid request
    "gameID": <int>,    // python memory id of game object in game server
    "data": {
        "kind": "playerRegistrationResponse",
        "playerAlias": <str>,   // user-selected player name from request message
        "playerID": <str>,      // associated core-game player identifier (e.g. alpha, beta) used game play ordering and to confirm registration
        "playerUUID": <str>,    // server-defined unique ID to protect against user-selected alias conflicts
    }
}
```

### Game Reset

+ gameReset resets the game state to the beginning of a game
+ It can be requested at any time, but must be done so simultaneously by both clients
+ The request takes no additional information

#### Request

```json
{
    "apiVersion": "v2022.07.26.0000.2p",
    "context": "gameReset",
    "playerAlias": <str>,   // user-selected name for their in-game avatar
    "playerUUID": <str>,    // server-defined unique ID to protect against user-selected alias conflicts
}
```

### Action Responses

+ When presented with a game phase response (e.g. movement phase request, engagement phase request, drift phase request), the server DOES NOT immediately update the game state and respond with a new game state as is done in the single-user game server.
+ Instead the server immediately responds with one of the following:
    + WAITING response (i.e. waiting for other player's action selection)
    + ADVANCING response (i.e. both players' action selections are present, this just says that the game state will be updated, but doesn't actually present the new game state information which is the responsibility of the PUB socket)
    + or an error (i.e. something about the request was invalid)

#### Waiting and Advancing Responses

```json
{
    "apiVersion": "v2022.07.26.0000.2p",
    "context": "gameReset" OR "movementPhase" OR "engagementPhase" OR "driftPhase",    // same context as action request
    "gameID": <int>,    // python memory id of game object in game server
    "data": {
        "kind": "waitingResponse" OR "advancingResponse",
    }
}
```

### Drift Phase

#### Request

```json
{
    "apiVersion": "v2022.07.22.0000.1p",
    "context": "driftPhase",
    "playerAlias": <str>,   // user-selected name for their in-game avatar
    "playerUUID": <str>,    // server-defined unique ID to protect against user-selected alias conflicts
}
```

### Movement Phase

+ The unity client sends movement selections as a request to the python server to update the game state given the movement selections

#### Request


```json
{
    "apiVersion": "v2022.07.26.0000.2p",
    "context": "movementPhase",
    "playerAlias": <str>,   // user-selected name for their in-game avatar
    "playerUUID": <str>,    // server-defined unique ID to protect against user-selected alias conflicts
    "data": {
        "kind": "movementPhaseRequest",     // reserved property name. value declares this is a movement selection request
        "movementSelections": [
            {
                "pieceID": <str>,       // unique identifier of each player's piece in <player>_<role>_<num> format
                "actionType": <str>     // selected action type for piece: noop, prograde, retrograde, radial_in, radial_out
            },
            {
                "pieceID": <str>,       // unique identifier of each player's piece in <player>_<role>_<num> format
                "actionType": <str>     // selected action type for piece: noop, prograde, retrograde, radial_in, radial_out
            },
            ...                         // one entry for each piece
        ]
    }
}
```

### Engagement Phase

+ The unity client sends engagement selections as a request to the python server to resolve the engagements and update the game state given the movement selections

#### Request

```json
{
    "apiVersion": "v2022.07.26.0000.2p",
    "context": "engagementPhase",
    "playerAlias": <str>,   // user-selected name for their in-game avatar
    "playerUUID": <str>,    // server-defined unique ID to protect against user-selected alias conflicts
    "data": {
        "kind": "engagementPhaseRequest",  // reserved property name. value declares this is an engagement selection
        "engagementSelections": [
            {             
                "pieceID": <str>,       // unique identifier of each game piece in <player>_<role>_<num> format
                "actionType": <str>,    // selected action type for piece: noop, guard, shoot, collide
                "targetID": <str>,      // unique ID of piece to target. For noop, pieceID should equal targetID
            },
            {             
                "pieceID": <str>,       // unique identifier of each game piece in <player>_<role>_<num> format
                "actionType": <str>,    // selected action type for piece: noop, guard, shoot, collide
                "targetID": <str>,      // unique ID of piece to target. For noop, pieceID should equal targetID
            },
            ...                         // one entry for each piece
        ]
    }
}
```

### Published Game State

+ After both players send valid action requests, a game state will be published via the PUB socket

```json
{ 
    "apiVersion": "v2022.07.26.0000.2p",
    "context": "movementPhase" OR "engagementPhase" OR "driftPhase",
    "gameID": <int>,    // python memory id of game server
    "data": {
        "kind": "movementPhaseResponse" OR "engagementPhaseResponse" OR "driftPhaseResponse",  // reserved property name. value declares this is an engagement selection
        "playerRegistry": [ // mapping between player IDs (backend) and player aliases (frontend). UUIDs not included because each UUID is meant to be a secret known only by the server and the respective player client
            {
                "playerID" : "alpha",   // name of player in python backend 
                "playerAlias" : <str>,  // associated player alias chosen by user client
            },
            {
                "playerID" : "beta",    // name of player in python backend 
                "playerAlias" : <str>,  // associated player alias chosen by user client
            },
        ],      
        "gameState": {              // full description of state of game
            "turnNumber": <int>,    // number of whole turns
            "turnPhase": "drift" OR "engagement" OR "movement", // string descriptor of resulting turn phase (engagement results in drift)
            "gameDone": <bool>,         // boolean true if game is done
            "goalSectorAlpha": <int>,   // sector number of player alpha's goal
            "goalSectorBeta": <int>,    // sector number of player beta's goal
            "scoreAlpha": <float>,      // cumulative score of player alpha
            "scoreBeta": <float>,       // cumulative score of player beta
            "tokenStates": [            // state of each piece on the board
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [],   // list of legal actions for token (empty for drift phase)
                },
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [],   // list of legal actions for token (empty for drift phase)
                },
                ...     // one entry for each piece
            ]
        },
        "resolutionSequence": [
            {
                "actionType": <str>,     // selected action type for piece: noop, guard, shoot, collide
                "attackerID": <str>,     // pieceID of attacker piece.
                "targetID": <str>,       // pieceID of targeted piece.
                "guardianID": <str>,     // pieceID of guardian piece.
                "probability": <float>,     // probability of success
                "success": <bool>           // boolean if the action was successful
            },
            {
                "actionType": <str>,     // selected action type for piece: noop, guard, shoot, collide
                "attackerID": <str>,     // pieceID of attacker piece.
                "targetID": <str>,       // pieceID of targeted piece.
                "guardianID": <str>,     // pieceID of guardian piece.
                "probability": <float>,     // probability of success
                "success": <bool>           // boolean if the action was successful
            },
        ...     // one entry for each piece
        ]
    }
}
```

## v2022.02.02.0000.display

### v2022.02.02.0000.display Changeset

+ Defines a new API for display of saved games using Unity
+ Removes server/client model and writes both actions and responses
+ For now I have left the "request"/"response" language in place to minimize changes from the existing API, but we may want to revise that language.
+ Game reset and drift phase requests have been eliminated, although responses have been retained.

### Game Reset and Drift Phase

+ These are two separate messages provide a response giving the new game state

#### Response

```json
{
    "apiVersion": "v2022.02.02.0000.display",
    "context": "gameReset" OR "driftPhase",
    "gameID": <int>,    // python memory id of game server
    "data": {
        "kind": "gameResetResponse" OR "driftPhaseResponse", // reserved property name. value declares this is a turn initiation response
        "gameState": {          // full description of state of game
            "turnNumber": 0,    // number of whole turns
            "turnPhase": "movement", // string descriptor of turn phase (movement, engagment, drift)
            "gameDone": <bool>, // boolean true if game is done
            "goalSectorAlpha": <int>,   // sector number of player alpha's goal
            "goalSectorBeta": <int>,    // sector number of player beta's goal
            "scoreAlpha": <float>,      // cumulative score of player alpha
            "scoreBeta": <float>,       // cumulative score of player beta
            "tokenStates": [            // state of each piece on the board
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [   // list of legal actions for token
                        {
                            "actionType": <str> // legal movement action
                        },
                        {
                            "actionType": <str> // legal movement action
                        },
                        ...     // one for each legal movement actions
                    ],
                },
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [   // list of legal actions for token
                        {
                            "actionType": <str> // legal movement action
                        },
                        {
                            "actionType": <str> // legal movement action
                        },
                        ...     // one for each legal movement actions
                    ],
                },
                ...     // one entry for each piece
            ],
        }
    }
}
```

### Movement Phase

+ A request message indicates the actions selected by the RL agent
+ A response message indicates the game state after the actions have been executed

#### Request


```json
{
    "apiVersion": "v2022.02.02.0000.display",
    "context": "movementPhase",
    "data": {
        "kind": "movementPhaseRequest",     // reserved property name. value declares this is a movement selection request
        "movementSelections": [
            {
                "pieceID": <str>,       // unique identifier of each game piece in <player>_<role>_<num> format
                "actionType": <str>     // selected action type for piece: noop, prograde, retrograde, radial_in, radial_out
            },
            {
                "pieceID": <str>,       // unique identifier of each game piece in <player>_<role>_<num> format
                "actionType": <str>     // selected action type for piece: noop, prograde, retrograde, radial_in, radial_out
            },
            ...                         // one entry for each piece
        ]
    }
}
```

#### Response

```json
{
    "apiVersion": "v2022.02.02.0000.display",
    "context": "movementPhase",
    "gameID": <int>,    // python memory id of game server
    "data": {
        "kind": "movementPhaseResponse", // reserved property name. value declares this is a turn initiation response
        "gameState": {              // full description of state of game
            "turnNumber": <int>,    // number of whole turns
            "turnPhase": "engagement",  // string descriptor of resulting turn phase (movement results in engagement)
            "gameDone": <bool>,         // boolean true if game is done
            "goalSectorAlpha": <int>,   // sector number of player alpha's goal
            "goalSectorBeta": <int>,    // sector number of player beta's goal
            "scoreAlpha": <float>,      // cumulative score of player alpha
            "scoreBeta": <float>,       // cumulative score of player beta
            "tokenStates": [            // state of each piece on the board
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [   // list of legal actions for token
                        {
                            "actionType": <str>,    // legal engagement action
                            "targetID": <str>,      // unique ID of target token.
                        },
                        {
                            "actionType": <str>,    // legal engagement action
                            "targetID": <str>,      // unique ID of target token.
                        },
                        ...     // one for each legal movement actions
                    ],
                },
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [   // list of legal actions for token
                        {
                            "actionType": <str>,    // legal engagement action
                            "targetID": <str>,      // unique ID of target token.
                        },
                        {
                            "actionType": <str>,    // legal engagement action
                            "targetID": <str>,      // unique ID of target token.
                        },
                        ...     // one for each legal movement actions
                    ],
                },
                ...     // one entry for each piece
            ]
        }
    }
}
```

### Engagement Phase

+ A request message indicates the actions selected by the RL agent
+ A response message indicates the game state after the actions have been executed

#### Request

```json
{
    "apiVersion": "v2022.02.02.0000.display",
    "context": "engagementPhase",
    "data": {
        "kind": "engagementPhaseRequest",  // reserved property name. value declares this is an engagement selection
        "engagementSelections": [
            {             
                "pieceID": <str>,       // unique identifier of each game piece in <player>_<role>_<num> format
                "actionType": <str>,    // selected action type for piece: noop, guard, shoot, collide
                "targetID": <str>,      // unique ID of piece to target. For noop, pieceID should equal targetID
            },
            {             
                "pieceID": <str>,       // unique identifier of each game piece in <player>_<role>_<num> format
                "actionType": <str>,    // selected action type for piece: noop, guard, shoot, collide
                "targetID": <str>,      // unique ID of piece to target. For noop, pieceID should equal targetID
            },
            ...                         // one entry for each piece
        ]
    }
}
```

#### Response

```json
{ 
    "apiVersion": "v2022.02.02.0000.display",
    "context": "engagementPhase",
    "gameID": <int>,    // python memory id of game server
    "data": {
        "kind": "engagementPhaseResponse",  // reserved property name. value declares this is an engagement selection
        "gameState": {              // full description of state of game
            "turnNumber": <int>,    // number of whole turns
            "turnPhase": "drift",       // string descriptor of resulting turn phase (engagement results in drift)
            "gameDone": <bool>,         // boolean true if game is done
            "goalSectorAlpha": <int>,   // sector number of player alpha's goal
            "goalSectorBeta": <int>,    // sector number of player beta's goal
            "scoreAlpha": <float>,      // cumulative score of player alpha
            "scoreBeta": <float>,       // cumulative score of player beta
            "tokenStates": [            // state of each piece on the board
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [],   // list of legal actions for token (empty for drift phase)
                },
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [],   // list of legal actions for token (empty for drift phase)
                },
                ...     // one entry for each piece
            ]
        },
        "resolutionSequence": [
            {
                "actionType": <str>,     // selected action type for piece: noop, guard, shoot, collide
                "attackerID": <str>,     // pieceID of attacker piece.
                "targetID": <str>,       // pieceID of targeted piece.
                "guardianID": <str>,     // pieceID of guardian piece.
                "probability": <float>,     // probability of success
                "success": <bool>           // boolean if the action was successful
            },
            {
                "actionType": <str>,     // selected action type for piece: noop, guard, shoot, collide
                "attackerID": <str>,     // pieceID of attacker piece.
                "targetID": <str>,       // pieceID of targeted piece.
                "guardianID": <str>,     // pieceID of guardian piece.
                "probability": <float>,     // probability of success
                "success": <bool>           // boolean if the action was successful
            },
        ...     // one entry for each piece
        ]
    }
}
```

## v2021.11.18.0000.2p

### v2021.11.18.0000.2p Changeset

+ Defines a new API for 2-player game server
+ Game server consists of ROUTER and PUB sockets. Player clients consist of REQ and SUB sockets
+ Player clients make action requests via the REQ socket which is handled by the game server ROUTER socket
+ Game server sends game state updates via the PUB socket which is handled by the player clients' SUB socket
+ Adds error message response

### Error Messaging

This is a general-purpose error response message

#### Error Message Response
```json
{
    "apiVersion": "v2021.11.18.0000.2p",
    "context": <str>,    // same context as invalid request
    "gameID": <int>,    // python memory id of game object in game server
    "error": {
        "message": <str>    // error message
    }
}
```

### Player Registration

This request-response enables a connected player client to register in one of the player slots of the game

#### Request
```json
{
    "apiVersion": "v2021.11.18.0000.2p",
    "context": "playerRegistration",    // same context as invalid request
    "playerAlias": <str>,             // user-select name for their in-game avatar
}
```

#### Response

if a player slot is available, the server will respond with the following message, otherwise it will send an error

```json
{
    "apiVersion": "v2021.11.18.0000.2p",
    "context": "playerRegistration",    // same context as invalid request
    "gameID": <int>,    // python memory id of game object in game server
    "data": {
        "kind": "playerRegistrationResponse",
        "playerAlias": <str>,   // user-selected player name from request message
        "playerID": <str>,      // associated backend player identifier (e.g. alpha, beta) to confirm registration
    }
}
```

### Game Reset

+ gameReset resets the game state to the beginning of a game
+ It can be requested at any time, but must be done so simultaneously by both clients
+ The request takes no additional information

#### Request

```json
{
    "apiVersion": "v2021.09.02.0000",
    "context": "gameReset",
    "playerAlias": <str>,             // user-select name for their in-game avatar
}
```

### Action Responses

+ When presented with a game phase response (e.g. movement phase request, engagement phase request, drift phase request), the server DOES NOT immediately update the game state and respond with a new game state as is done in the single-user game server.
+ Instead the server immediately responds with one of the following:
    + WAITING response (i.e. waiting for other player's action selection)
    + ADVANCING response (i.e. both players' action selections are present, this just says that the game state will be updated, but doesn't actually present the new game state information which is the responsibility of the PUB socket)
    + or an error (i.e. something about the request was invalid)

#### Waiting and Advancing Responses

```json
{
    "apiVersion": "v2021.11.18.0000.2p",
    "context": "gameReset" OR "movementPhase" OR "engagementPhase" OR "driftPhase",    // same context as action request
    "gameID": <int>,    // python memory id of game object in game server
    "data": {
        "kind": "waitingResponse" OR "advancingResponse",
    }
}
```

### Drift Phase

#### Request

```json
{
    "apiVersion": "v2021.11.18.0000.1p",
    "context": "driftPhase",
    "playerAlias": <str>,             // user-select name for their in-game avatar
}
```

### Movement Phase

+ The unity client sends movement selections as a request to the python server to update the game state given the movement selections

#### Request


```json
{
    "apiVersion": "v2021.11.18.0000.2p",
    "context": "movementPhase",
    "playerAlias": <str>,             // user-select name for their in-game avatar
    "data": {
        "kind": "movementPhaseRequest",     // reserved property name. value declares this is a movement selection request
        "movementSelections": [
            {
                "pieceID": <str>,       // unique identifier of each player's piece in <player>_<role>_<num> format
                "actionType": <str>     // selected action type for piece: noop, prograde, retrograde, radial_in, radial_out
            },
            {
                "pieceID": <str>,       // unique identifier of each player's piece in <player>_<role>_<num> format
                "actionType": <str>     // selected action type for piece: noop, prograde, retrograde, radial_in, radial_out
            },
            ...                         // one entry for each piece
        ]
    }
}
```

### Engagement Phase

+ The unity client sends engagement selections as a request to the python server to resolve the engagements and update the game state given the movement selections

#### Request

```json
{
    "apiVersion": "v2021.11.18.0000.2p",
    "context": "engagementPhase",
    "playerAlias": <str>,             // user-select name for their in-game avatar
    "data": {
        "kind": "engagementPhaseRequest",  // reserved property name. value declares this is an engagement selection
        "engagementSelections": [
            {             
                "pieceID": <str>,       // unique identifier of each game piece in <player>_<role>_<num> format
                "actionType": <str>,    // selected action type for piece: noop, guard, shoot, collide
                "targetID": <str>,      // unique ID of piece to target. For noop, pieceID should equal targetID
            },
            {             
                "pieceID": <str>,       // unique identifier of each game piece in <player>_<role>_<num> format
                "actionType": <str>,    // selected action type for piece: noop, guard, shoot, collide
                "targetID": <str>,      // unique ID of piece to target. For noop, pieceID should equal targetID
            },
            ...                         // one entry for each piece
        ]
    }
}
```

### Published Game State

+ After both players send valid action requests, a game state will be published via the PUB socket

```json
{ 
    "apiVersion": "v2021.11.18.0000.2p",
    "context": "movementPhase" OR "engagementPhase" OR "driftPhase",
    "gameID": <int>,    // python memory id of game server
    "data": {
        "kind": "movementPhaseResponse" OR "engagementPhaseResponse" OR "driftPhaseResponse",  // reserved property name. value declares this is an engagement selection
        "playerRegistry": [ // mapping between player IDs (backend) and player aliases (frontend)
            {
                "playerID" : "alpha",   // name of player in python backend 
                "playerAlias" : <str>,  // associated player alias chosen by user client
            },
            {
                "playerID" : "beta",    // name of player in python backend 
                "playerAlias" : <str>,  // associated player alias chosen by user client
            },
        ],      
        "gameState": {              // full description of state of game
            "turnNumber": <int>,    // number of whole turns
            "turnPhase": "drift" OR "engagement" OR "movement", // string descriptor of resulting turn phase (engagement results in drift)
            "gameDone": <bool>,         // boolean true if game is done
            "goalSectorAlpha": <int>,   // sector number of player alpha's goal
            "goalSectorBeta": <int>,    // sector number of player beta's goal
            "scoreAlpha": <float>,      // cumulative score of player alpha
            "scoreBeta": <float>,       // cumulative score of player beta
            "tokenStates": [            // state of each piece on the board
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [],   // list of legal actions for token (empty for drift phase)
                },
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [],   // list of legal actions for token (empty for drift phase)
                },
                ...     // one entry for each piece
            ]
        },
        "resolutionSequence": [
            {
                "actionType": <str>,     // selected action type for piece: noop, guard, shoot, collide
                "attackerID": <str>,     // pieceID of attacker piece.
                "targetID": <str>,       // pieceID of targeted piece.
                "guardianID": <str>,     // pieceID of guardian piece.
                "probability": <float>,     // probability of success
                "success": <bool>           // boolean if the action was successful
            },
            {
                "actionType": <str>,     // selected action type for piece: noop, guard, shoot, collide
                "attackerID": <str>,     // pieceID of attacker piece.
                "targetID": <str>,       // pieceID of targeted piece.
                "guardianID": <str>,     // pieceID of guardian piece.
                "probability": <float>,     // probability of success
                "success": <bool>           // boolean if the action was successful
            },
        ...     // one entry for each piece
        ]
    }
}
```

## v2021.11.18.0000.1p

### v2021.11.18 Changeset

+ changing 'id' to 'gameID' for consistency between 1p and 2p

### Game Reset and Drift Phase

+ These are two seperate requests that both result in a response giving the new game state
+ gameReset resets the game state. The request takes no additional information
+ driftPhase advances the game state passed the drift phase and starts a new turn. The request takes no additional information

#### Game Reset and Drift Phase Requests

```json
{
    "apiVersion": "v2021.11.18.0000.1p",
    "context": "gameReset" OR "driftPhase"
}
```

#### Response

```json
{
    "apiVersion": "v2021.11.18.0000.1p",
    "context": "gameReset" OR "driftPhase",
    "gameID": <int>,    // python memory id of game server
    "data": {
        "kind": "gameResetResponse" OR "driftPhaseResponse", // reserved property name. value declares this is a turn initiation response
        "gameState": {          // full description of state of game
            "turnNumber": 0,    // number of whole turns
            "turnPhase": "movement", // string descriptor of turn phase (movement, engagment, drift)
            "gameDone": <bool>, // boolean true if game is done
            "goalSectorAlpha": <int>,   // sector number of player alpha's goal
            "goalSectorBeta": <int>,    // sector number of player beta's goal
            "scoreAlpha": <float>,      // cumulative score of player alpha
            "scoreBeta": <float>,       // cumulative score of player beta
            "tokenStates": [            // state of each piece on the board
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [   // list of legal actions for token
                        {
                            "actionType": <str> // legal movement action
                        },
                        {
                            "actionType": <str> // legal movement action
                        },
                        ...     // one for each legal movement actions
                    ],
                },
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [   // list of legal actions for token
                        {
                            "actionType": <str> // legal movement action
                        },
                        {
                            "actionType": <str> // legal movement action
                        },
                        ...     // one for each legal movement actions
                    ],
                },
                ...     // one entry for each piece
            ],
        }
    }
}
```

### Movement Phase

+ The unity client sends movement selections as a request to the python server to update the game state given the movement selections

#### Request


```json
{
    "apiVersion": "v2021.11.18.0000.1p",
    "context": "movementPhase",
    "data": {
        "kind": "movementPhaseRequest",     // reserved property name. value declares this is a movement selection request
        "movementSelections": [
            {
                "pieceID": <str>,       // unique identifier of each game piece in <player>_<role>_<num> format
                "actionType": <str>     // selected action type for piece: noop, prograde, retrograde, radial_in, radial_out
            },
            {
                "pieceID": <str>,       // unique identifier of each game piece in <player>_<role>_<num> format
                "actionType": <str>     // selected action type for piece: noop, prograde, retrograde, radial_in, radial_out
            },
            ...                         // one entry for each piece
        ]
    }
}
```

#### Response

```json
{
    "apiVersion": "v2021.11.18.0000.1p",
    "context": "movementPhase",
    "gameID": <int>,    // python memory id of game server
    "data": {
        "kind": "movementPhaseResponse", // reserved property name. value declares this is a turn initiation response
        "gameState": {              // full description of state of game
            "turnNumber": <int>,    // number of whole turns
            "turnPhase": "engagement",  // string descriptor of resulting turn phase (movement results in engagement)
            "gameDone": <bool>,         // boolean true if game is done
            "goalSectorAlpha": <int>,   // sector number of player alpha's goal
            "goalSectorBeta": <int>,    // sector number of player beta's goal
            "scoreAlpha": <float>,      // cumulative score of player alpha
            "scoreBeta": <float>,       // cumulative score of player beta
            "tokenStates": [            // state of each piece on the board
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [   // list of legal actions for token
                        {
                            "actionType": <str>,    // legal engagement action
                            "targetID": <str>,      // unique ID of target token.
                        },
                        {
                            "actionType": <str>,    // legal engagement action
                            "targetID": <str>,      // unique ID of target token.
                        },
                        ...     // one for each legal movement actions
                    ],
                },
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [   // list of legal actions for token
                        {
                            "actionType": <str>,    // legal engagement action
                            "targetID": <str>,      // unique ID of target token.
                        },
                        {
                            "actionType": <str>,    // legal engagement action
                            "targetID": <str>,      // unique ID of target token.
                        },
                        ...     // one for each legal movement actions
                    ],
                },
                ...     // one entry for each piece
            ]
        }
    }
}
```

### Engagement Phase

+ The unity client sends engagement selections as a request to the python server to resolve the engagements and update the game state given the movement selections

#### Request

```json
{
    "apiVersion": "v2021.11.18.0000.1p",
    "context": "engagementPhase",
    "data": {
        "kind": "engagementPhaseRequest",  // reserved property name. value declares this is an engagement selection
        "engagementSelections": [
            {             
                "pieceID": <str>,       // unique identifier of each game piece in <player>_<role>_<num> format
                "actionType": <str>,    // selected action type for piece: noop, guard, shoot, collide
                "targetID": <str>,      // unique ID of piece to target. For noop, pieceID should equal targetID
            },
            {             
                "pieceID": <str>,       // unique identifier of each game piece in <player>_<role>_<num> format
                "actionType": <str>,    // selected action type for piece: noop, guard, shoot, collide
                "targetID": <str>,      // unique ID of piece to target. For noop, pieceID should equal targetID
            },
            ...                         // one entry for each piece
        ]
    }
}
```

#### Response

```json
{ 
    "apiVersion": "v2021.11.18.0000.1p",
    "context": "engagementPhase",
    "gameID": <int>,    // python memory id of game server
    "data": {
        "kind": "engagementPhaseResponse",  // reserved property name. value declares this is an engagement selection
        "gameState": {              // full description of state of game
            "turnNumber": <int>,    // number of whole turns
            "turnPhase": "drift",       // string descriptor of resulting turn phase (engagement results in drift)
            "gameDone": <bool>,         // boolean true if game is done
            "goalSectorAlpha": <int>,   // sector number of player alpha's goal
            "goalSectorBeta": <int>,    // sector number of player beta's goal
            "scoreAlpha": <float>,      // cumulative score of player alpha
            "scoreBeta": <float>,       // cumulative score of player beta
            "tokenStates": [            // state of each piece on the board
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [],   // list of legal actions for token (empty for drift phase)
                },
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [],   // list of legal actions for token (empty for drift phase)
                },
                ...     // one entry for each piece
            ]
        },
        "resolutionSequence": [
            {
                "actionType": <str>,     // selected action type for piece: noop, guard, shoot, collide
                "attackerID": <str>,     // pieceID of attacker piece.
                "targetID": <str>,       // pieceID of targeted piece.
                "guardianID": <str>,     // pieceID of guardian piece.
                "probability": <float>,     // probability of success
                "success": <bool>           // boolean if the action was successful
            },
            {
                "actionType": <str>,     // selected action type for piece: noop, guard, shoot, collide
                "attackerID": <str>,     // pieceID of attacker piece.
                "targetID": <str>,       // pieceID of targeted piece.
                "guardianID": <str>,     // pieceID of guardian piece.
                "probability": <float>,     // probability of success
                "success": <bool>           // boolean if the action was successful
            },
        ...     // one entry for each piece
        ]
    }
}
```

## v2021.09.02

### v2021.09.02 Changeset

+ Adding distinct requests for gameReset and driftPhase

### Game Reset and Drift Phase

+ These are two seperate requests that both result in a response giving the new game state
+ gameReset resets the game state. The request takes no additional information
+ driftPhase advances the game state passed the drift phase and starts a new turn. The request takes no additional information

#### Game Reset and Drift Phase Requests

```json
{
    "apiVersion": "v2021.09.02.0000",
    "context": "gameReset" OR "driftPhase"
}
```

#### Response

```json
{
    "apiVersion": "v2021.09.02.0000",
    "context": "gameReset" OR "driftPhase",
    "id": <int>,    // python memory id of game server
    "data": {
        "kind": "gameResetResponse" OR "driftPhaseResponse", // reserved property name. value declares this is a turn initiation response
        "gameState": {          // full description of state of game
            "turnNumber": 0,    // number of whole turns
            "turnPhase": "movement", // string descriptor of turn phase (movement, engagment, drift)
            "gameDone": <bool>, // boolean true if game is done
            "goalSectorAlpha": <int>,   // sector number of player alpha's goal
            "goalSectorBeta": <int>,    // sector number of player beta's goal
            "scoreAlpha": <float>,      // cumulative score of player alpha
            "scoreBeta": <float>,       // cumulative score of player beta
            "tokenStates": [            // state of each piece on the board
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [   // list of legal actions for token
                        {
                            "actionType": <str> // legal movement action
                        },
                        {
                            "actionType": <str> // legal movement action
                        },
                        ...     // one for each legal movement actions
                    ],
                },
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [   // list of legal actions for token
                        {
                            "actionType": <str> // legal movement action
                        },
                        {
                            "actionType": <str> // legal movement action
                        },
                        ...     // one for each legal movement actions
                    ],
                },
                ...     // one entry for each piece
            ],
        }
    }
}
```

### Movement Phase

+ The unity client sends movement selections as a request to the python server to update the game state given the movement selections

#### Request


```json
{
    "apiVersion": "v2021.09.02.0000",
    "context": "movementPhase",
    "data": {
        "kind": "movementPhaseRequest",     // reserved property name. value declares this is a movement selection request
        "movementSelections": [
            {
                "pieceID": <str>,       // unique identifier of each game piece in <player>_<role>_<num> format
                "actionType": <str>     // selected action type for piece: noop, prograde, retrograde, radial_in, radial_out
            },
            {
                "pieceID": <str>,       // unique identifier of each game piece in <player>_<role>_<num> format
                "actionType": <str>     // selected action type for piece: noop, prograde, retrograde, radial_in, radial_out
            },
            ...                         // one entry for each piece
        ]
    }
}
```

#### Response

```json
{
    "apiVersion": "v2021.09.02.0000",
    "context": "movementPhase",
    "id": <int>,    // python memory id of game server
    "data": {
        "kind": "movementPhaseResponse", // reserved property name. value declares this is a turn initiation response
        "gameState": {              // full description of state of game
            "turnNumber": <int>,    // number of whole turns
            "turnPhase": "engagement",  // string descriptor of resulting turn phase (movement results in engagement)
            "gameDone": <bool>,         // boolean true if game is done
            "goalSectorAlpha": <int>,   // sector number of player alpha's goal
            "goalSectorBeta": <int>,    // sector number of player beta's goal
            "scoreAlpha": <float>,      // cumulative score of player alpha
            "scoreBeta": <float>,       // cumulative score of player beta
            "tokenStates": [            // state of each piece on the board
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [   // list of legal actions for token
                        {
                            "actionType": <str>,    // legal engagement action
                            "targetID": <str>,      // unique ID of target token.
                        },
                        {
                            "actionType": <str>,    // legal engagement action
                            "targetID": <str>,      // unique ID of target token.
                        },
                        ...     // one for each legal movement actions
                    ],
                },
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [   // list of legal actions for token
                        {
                            "actionType": <str>,    // legal engagement action
                            "targetID": <str>,      // unique ID of target token.
                        },
                        {
                            "actionType": <str>,    // legal engagement action
                            "targetID": <str>,      // unique ID of target token.
                        },
                        ...     // one for each legal movement actions
                    ],
                },
                ...     // one entry for each piece
            ]
        }
    }
}
```

### Engagement Phase

+ The unity client sends engagement selections as a request to the python server to resolve the engagements and update the game state given the movement selections

#### Request

```json
{
    "apiVersion": "v2021.09.02.0000",
    "context": "engagementPhase",
    "data": {
        "kind": "engagementPhaseRequest",  // reserved property name. value declares this is an engagement selection
        "engagementSelections": [
            {             
                "pieceID": <str>,       // unique identifier of each game piece in <player>_<role>_<num> format
                "actionType": <str>,    // selected action type for piece: noop, guard, shoot, collide
                "targetID": <str>,      // unique ID of piece to target. For noop, pieceID should equal targetID
            },
            {             
                "pieceID": <str>,       // unique identifier of each game piece in <player>_<role>_<num> format
                "actionType": <str>,    // selected action type for piece: noop, guard, shoot, collide
                "targetID": <str>,      // unique ID of piece to target. For noop, pieceID should equal targetID
            },
            ...                         // one entry for each piece
        ]
    }
}
```

#### Response

```json
{ 
    "apiVersion": "v2021.09.02.0000",
    "context": "engagementPhase",
    "id": <int>,    // python memory id of game server
    "data": {
        "kind": "engagementPhaseResponse",  // reserved property name. value declares this is an engagement selection
        "gameState": {              // full description of state of game
            "turnNumber": <int>,    // number of whole turns
            "turnPhase": "drift",       // string descriptor of resulting turn phase (engagement results in drift)
            "gameDone": <bool>,         // boolean true if game is done
            "goalSectorAlpha": <int>,   // sector number of player alpha's goal
            "goalSectorBeta": <int>,    // sector number of player beta's goal
            "scoreAlpha": <float>,      // cumulative score of player alpha
            "scoreBeta": <float>,       // cumulative score of player beta
            "tokenStates": [            // state of each piece on the board
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [],   // list of legal actions for token (empty for drift phase)
                },
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [],   // list of legal actions for token (empty for drift phase)
                },
                ...     // one entry for each piece
            ]
        },
        "resolutionSequence": [
            {
                "actionType": <str>,     // selected action type for piece: noop, guard, shoot, collide
                "attackerID": <str>,     // pieceID of attacker piece.
                "targetID": <str>,       // pieceID of targeted piece.
                "guardianID": <str>,     // pieceID of guardian piece.
                "probability": <float>,     // probability of success
                "success": <bool>           // boolean if the action was successful
            },
            {
                "actionType": <str>,     // selected action type for piece: noop, guard, shoot, collide
                "attackerID": <str>,     // pieceID of attacker piece.
                "targetID": <str>,       // pieceID of targeted piece.
                "guardianID": <str>,     // pieceID of guardian piece.
                "probability": <float>,     // probability of success
                "success": <bool>           // boolean if the action was successful
            },
        ...     // one entry for each piece
        ]
    }
}
```

## v2021.07.06

### v2021.07.06 Changeset

+ Add a `gameDone` subfield to `data.gameState`
+ Added `scoreAlpha` and `scoreBeta` subfields to `data.gameState`
+ adding `legalActions` subfield to `data.gameState.tokenStates`
+ Documenting `id` usage for game object (was already present but not documented)
+ fixing `num_shots` to `ammo`

### Turn Initiliation

+ this comes at the beginning of the game as well as after the "Drift" phase in each turn 

#### Request

```json
{
    "apiVersion": "v2021.07.06.0000",
    "context": "turnInit"
}
```

#### Response

```json
{
    "apiVersion": "v2021.07.06.0000",
    "context": "turnInit",
    "id": <int>,    // python memory id of game server
    "data": {
        "kind": "turnInitResponse", // reserved property name. value declares this is a turn initiation response
        "gameState": {          // full description of state of game
            "turnNumber": 0,    // number of whole turns
            "turnPhase": "movement", // string descriptor of turn phase (movement, engagment, drift)
            "gameDone": <bool>, // boolean true if game is done
            "goalSectorAlpha": <int>,   // sector number of player alpha's goal
            "goalSectorBeta": <int>,    // sector number of player beta's goal
            "scoreAlpha": <float>,      // cumulative score of player alpha
            "scoreBeta": <float>,       // cumulative score of player beta
            "tokenStates": [            // state of each piece on the board
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [   // list of legal actions for token
                        {
                            "actionType": <str> // legal movement action
                        },
                        {
                            "actionType": <str> // legal movement action
                        },
                        ...     // one for each legal movement actions
                    ],
                },
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [   // list of legal actions for token
                        {
                            "actionType": <str> // legal movement action
                        },
                        {
                            "actionType": <str> // legal movement action
                        },
                        ...     // one for each legal movement actions
                    ],
                },
                ...     // one entry for each piece
            ],
        }
    }
}
```

### Movement Phase

+ The unity client sends movement selections as a request to the python server to update the game state given the movement selections

#### Request


```json
{
    "apiVersion": "v2021.07.06.0000",
    "context": "movementPhase",
    "data": {
        "kind": "movementPhaseRequest",     // reserved property name. value declares this is a movement selection request
        "movementSelections": [
            {
                "pieceID": <str>,       // unique identifier of each game piece in <player>_<role>_<num> format
                "actionType": <str>     // selected action type for piece: noop, prograde, retrograde, radial_in, radial_out
            },
            {
                "pieceID": <str>,       // unique identifier of each game piece in <player>_<role>_<num> format
                "actionType": <str>     // selected action type for piece: noop, prograde, retrograde, radial_in, radial_out
            },
            ...                         // one entry for each piece
        ]
    }
}
```

#### Response

```json
{
    "apiVersion": "v2021.07.06.0000",
    "context": "movementPhase",
    "id": <int>,    // python memory id of game server
    "data": {
        "kind": "movementPhaseResponse", // reserved property name. value declares this is a turn initiation response
        "gameState": {              // full description of state of game
            "turnNumber": <int>,    // number of whole turns
            "turnPhase": "engagement",  // string descriptor of resulting turn phase (movement results in engagement)
            "gameDone": <bool>,         // boolean true if game is done
            "goalSectorAlpha": <int>,   // sector number of player alpha's goal
            "goalSectorBeta": <int>,    // sector number of player beta's goal
            "scoreAlpha": <float>,      // cumulative score of player alpha
            "scoreBeta": <float>,       // cumulative score of player beta
            "tokenStates": [            // state of each piece on the board
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [   // list of legal actions for token
                        {
                            "actionType": <str>,    // legal engagement action
                            "targetID": <str>,      // unique ID of target token.
                        },
                        {
                            "actionType": <str>,    // legal engagement action
                            "targetID": <str>,      // unique ID of target token.
                        },
                        ...     // one for each legal movement actions
                    ],
                },
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [   // list of legal actions for token
                        {
                            "actionType": <str>,    // legal engagement action
                            "targetID": <str>,      // unique ID of target token.
                        },
                        {
                            "actionType": <str>,    // legal engagement action
                            "targetID": <str>,      // unique ID of target token.
                        },
                        ...     // one for each legal movement actions
                    ],
                },
                ...     // one entry for each piece
            ]
        }
    }
}
```

### Engagement Phase

+ The unity client sends engagement selections as a request to the python server to resolve the engagements and update the game state given the movement selections

#### Request

```json
{
    "apiVersion": "v2021.07.06.0000",
    "context": "engagementPhase",
    "data": {
        "kind": "engagementPhaseRequest",  // reserved property name. value declares this is an engagement selection
        "engagementSelections": [
            {             
                "pieceID": <str>,       // unique identifier of each game piece in <player>_<role>_<num> format
                "actionType": <str>,    // selected action type for piece: noop, guard, shoot, collide
                "targetID": <str>,      // unique ID of piece to target. For noop, pieceID should equal targetID
            },
            {             
                "pieceID": <str>,       // unique identifier of each game piece in <player>_<role>_<num> format
                "actionType": <str>,    // selected action type for piece: noop, guard, shoot, collide
                "targetID": <str>,      // unique ID of piece to target. For noop, pieceID should equal targetID
            },
            ...                         // one entry for each piece
        ]
    }
}
```

#### Response

```json
{ 
    "apiVersion": "v2021.07.06.0000",
    "context": "engagementPhase",
    "id": <int>,    // python memory id of game server
    "data": {
        "kind": "engagementPhaseResponse",  // reserved property name. value declares this is an engagement selection
        "gameState": {              // full description of state of game
            "turnNumber": <int>,    // number of whole turns
            "turnPhase": "drift",       // string descriptor of resulting turn phase (engagement results in drift)
            "gameDone": <bool>,         // boolean true if game is done
            "goalSectorAlpha": <int>,   // sector number of player alpha's goal
            "goalSectorBeta": <int>,    // sector number of player beta's goal
            "scoreAlpha": <float>,      // cumulative score of player alpha
            "scoreBeta": <float>,       // cumulative score of player beta
            "tokenStates": [            // state of each piece on the board
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [],   // list of legal actions for token (empty for drift phase)
                },
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                    "legalActions": [],   // list of legal actions for token (empty for drift phase)
                },
                ...     // one entry for each piece
            ]
        },
        "resolutionSequence": [
            {
                "actionType": <str>,     // selected action type for piece: noop, guard, shoot, collide
                "attackerID": <str>,     // pieceID of attacker piece.
                "targetID": <str>,       // pieceID of targeted piece.
                "guardianID": <str>,     // pieceID of guardian piece.
                "probability": <float>,     // probability of success
                "success": <bool>           // boolean if the action was successful
            },
            {
                "actionType": <str>,     // selected action type for piece: noop, guard, shoot, collide
                "attackerID": <str>,     // pieceID of attacker piece.
                "targetID": <str>,       // pieceID of targeted piece.
                "guardianID": <str>,     // pieceID of guardian piece.
                "probability": <float>,     // probability of success
                "success": <bool>           // boolean if the action was successful
            },
        ...     // one entry for each piece
        ]
    }
}
```

## v2021.05.14

### v2021.05.10 Changeset

+ Make `gameState` a subfield of `data`
+ Add `turnNumber` to `gameState`
+ Add `turnPhase` (e.g. movement, engagement, drift) to `gameState`
+ Add `missionSectorAlpha` and `missionSectorBeta` to `gameState`
+ Rename `player_one` and `player_two` to `alpha` and `beta`, respectively
+ Move piece states to `tokens` subfield of `gameState`, make a list of objects with `pieceID` as one of the members
+ Remove probabilities from engagement requests
+ Unify structure of messages across all contexts

### Turn Initiliation

+ this comes at the beginning of the game as well as after the "Drift" phase in each turn 

#### Request

```json
{
    "apiVersion": "v2021.05.14.0000",
    "context": "turnInit"
}
```

#### Response

```json
{
    "apiVersion": "v2021.05.14.0000",
    "context": "turnInit",
    "data": {
        "kind": "turnInitResponse", // reserved property name. value declares this is a turn initiation response
        "gameState": {          // full description of state of game
            "turnNumber": 0,    // number of whole turns
            "turnPhase": <str>, // string descriptor of turn phase (movement, engagment, drift)
            "goalSectorAlpha": <int>,   // sector number of player alpha's goal
            "goalSectorBeta": <int>,    // sector number of player beta's goal
            "tokenStates": [            // state of each piece on the board
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "num_shots": <int>, // number of kinetics shots remaining for piece
                },
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "num_shots": <int>, // number of kinetics shots remaining for piece
                },
                ...     // one entry for each piece
            ]
        }
    }
}
```

### Movement Phase

+ The unity client sends movement selections as a request to the python server to update the game state given the movement selections

#### Request


```json
{
    "apiVersion": "v2021.05.14.0000",
    "context": "movementPhase",
    "data": {
        "kind": "movementPhaseRequest",     // reserved property name. value declares this is a movement selection request
        "movementSelections": [
            {
                "pieceID": <str>,       // unique identifier of each game piece in <player>_<role>_<num> format
                "actionType": <str>     // selected action type for piece: noop, prograde, retrograde, radial_in, radial_out
            },
            {
                "pieceID": <str>,       // unique identifier of each game piece in <player>_<role>_<num> format
                "actionType": <str>     // selected action type for piece: noop, prograde, retrograde, radial_in, radial_out
            },
            ...                         // one entry for each piece
        ]
    }
}
```

#### Response

```json
{
    "apiVersion": "v2021.05.14.0000",
    "context": "movementPhase",
    "data": {
        "kind": "movementPhaseResponse", // reserved property name. value declares this is a turn initiation response
        "gameState": {              // full description of state of game
            "turnNumber": <int>,    // number of whole turns
            "turnPhase": <str>,         // string descriptor of turn phase (movement, engagment, drift)
            "goalSectorAlpha": <int>,   // sector number of player alpha's goal
            "goalSectorBeta": <int>,    // sector number of player beta's goal
            "tokenStates": [            // state of each piece on the board
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                },
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                },
                ...     // one entry for each piece
            ]
        }
    }
}
```

### Engagement Phase

+ The unity client sends engagement selections as a request to the python server to resolve the engagements and update the game state given the movement selections

#### Request

```json
{
    "apiVersion": "v2021.05.14.0000",
    "context": "engagementPhase",
    "data": {
        "kind": "engagementPhaseRequest",  // reserved property name. value declares this is an engagement selection
        "engagementSelections": [
            {             
                "pieceID": <str>,       // unique identifier of each game piece in <player>_<role>_<num> format
                "actionType": <str>,    // selected action type for piece: noop, guard, shoot, collide
                "targetID": <str>,      // unique ID of piece to target. left empty for non-targeted actions like movement
            },
            {             
                "pieceID": <str>,       // unique identifier of each game piece in <player>_<role>_<num> format
                "actionType": <str>,    // selected action type for piece: noop, guard, shoot, collide
                "targetID": <str>,      // unique ID of piece to target. left empty for non-targeted actions like movement
            },
            ...                         // one entry for each piece
        ]
    }
}
```

#### Response

```json
{ 
    "apiVersion": "v2021.05.14.0000",
    "context": "engagementPhase",
    "data": {
        "kind": "engagementPhaseResponse",  // reserved property name. value declares this is an engagement selection
        "gameState": {              // full description of state of game
            "turnNumber": <int>,    // number of whole turns
            "turnPhase": <str>,         // string descriptor of turn phase (movement, engagment, drift)
            "goalSectorAlpha": <int>,   // sector number of player alpha's goal
            "goalSectorBeta": <int>,    // sector number of player beta's goal
            "tokenStates": [            // state of each piece on the board
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                },
                {
                    "pieceID": <str>,   // unique identifier of each game piece in <player>_<role>_<num> format
                    "fuel": <float>,    // fuel remaining for piece
                    "role": <str>,      // the pieces role in the game (bludger, seeker)  
                    "position": <int>,  // the location (i.e. sector number) of the piece on the board
                    "ammo": <int>, // number of kinetics shots remaining for piece
                },
                ...     // one entry for each piece
            ]
        },
        "resolutionSequence": [
            {
                "actionType": <str>,     // selected action type for piece: noop, guard, shoot, collide
                "attackerID": <str>,     // pieceID of attacker piece.
                "targetID": <str>,       // pieceID of targeted piece.
                "guardianID": <str>,     // pieceID of guardian piece.
                "probability": <float>,     // probability of success
                "success": <bool>           // boolean if the action was successful
            },
            {
                "actionType": <str>,     // selected action type for piece: noop, guard, shoot, collide
                "attackerID": <str>,     // pieceID of attacker piece.
                "targetID": <str>,       // pieceID of targeted piece.
                "guardianID": <str>,     // pieceID of guardian piece.
                "probability": <float>,     // probability of success
                "success": <bool>           // boolean if the action was successful
            },
        ...     // one entry for each piece
        ]
    }
}
```

### JSON message implementation of apiVersion "v2021.05.14.0000"
Updated UNITY based message generator: R:\MAST\orbital_rescue_game\UNITY\Orbital.Defender.JSON.2021.05.20\
**NOTE:** These are representative of messages that could be passed back and forth and are not consistent with game state or # of tokens between them. In a real game, all tokens will be passed with each message where appropiate. 


### Turn Initialization

+ this comes at the beginning of the game as well as after the "Drift" phase in each turn 

#### Request

```json
{
    "apiVersion": "v2021.05.14.0000",
    "context": "turnInit"
}
```

#### Response

```json
{
    "apiVersion": "v2021.05.14.0000",
    "context": "turnInit",
    "data": {
        "kind": "turnInitResponse",
        "gameState": {
            "turnNumber": 0,
            "turnPhase": "startup",
            "goalSectorAlpha": 14,
            "goalSectorBeta": 28,
            "tokenStates": [
                {
                    "pieceID": "alpha_seeker_2",
                    "fuel": 100.0,
                    "role": "seeker",
                    "position": 19,
                    "ammo": 0
                },
                {
                    "pieceID": "alpha_bludger_3",
                    "fuel": 100.0,
                    "role": "bludger",
                    "position": 86,
                    "ammo": 1
                },
                {
                    "pieceID": "alpha_bludger_4",
                    "fuel": 100.0,
                    "role": "bludger",
                    "position": 83,
                    "ammo": 1
                },
                {
                    "pieceID": "beta_seeker_5",
                    "fuel": 100.0,
                    "role": "seeker",
                    "position": 67,
                    "ammo": 0
                },
                {
                    "pieceID": "beta_bludger_6",
                    "fuel": 100.0,
                    "role": "bludger",
                    "position": 6,
                    "ammo": 1
                },
                {
                    "pieceID": "beta_bludger_7",
                    "fuel": 100.0,
                    "role": "bludger",
                    "position": 42,
                    "ammo": 1
                }
            ]
        }
    }
}
```
### Movement Phase

+ The unity client sends movement selections as a request to the python server to update the game state given the movement selections

#### Request


```json
{
    "apiVersion": "v2021.05.14.0000",
    "context": "movementPhase",
    "data": {
        "kind": "movementPhaseRequest",
        "movementSelections": [
            {
                "pieceID": "alpha_asset_01",
                "actionType": "NOOP"
            },
            {
                "pieceID": "alpha_nmp_08",
                "actionType": "PROGRADE"
            },
            {
                "pieceID": "beta_asset_01",
                "actionType": "RADIAL_IN"
            }
        ]
    }
}
```

#### Response

```json
{
    "apiVersion": "v2021.05.14.0000",
    "context": "movementPhase",
    "data": {
        "kind": "turnInitResponse",
        "gameState": {
            "turnNumber": 0,
            "turnPhase": "movement",
            "goalSectorAlpha": 14,
            "goalSectorBeta": 28,
            "tokenStates": [
                {
                    "pieceID": "alpha_seeker_2",
                    "fuel": 100.0,
                    "role": "seeker",
                    "position": 33,
                    "ammo": 0
                },
                {
                    "pieceID": "alpha_bludger_3",
                    "fuel": 100.0,
                    "role": "bludger",
                    "position": 89,
                    "ammo": 1
                },
                {
                    "pieceID": "alpha_bludger_4",
                    "fuel": 100.0,
                    "role": "bludger",
                    "position": 36,
                    "ammo": 1
                },
                {
                    "pieceID": "beta_seeker_5",
                    "fuel": 100.0,
                    "role": "seeker",
                    "position": 64,
                    "ammo": 0
                },
                {
                    "pieceID": "beta_bludger_6",
                    "fuel": 100.0,
                    "role": "bludger",
                    "position": 14,
                    "ammo": 1
                },
                {
                    "pieceID": "beta_bludger_7",
                    "fuel": 100.0,
                    "role": "bludger",
                    "position": 48,
                    "ammo": 1
                }
            ]
        }
    }
}
```

### Engagement Phase

+ The unity client sends engagement selections as a request to the python server to resolve the engagements and update the game state given the movement selections

#### Request

```json
{
    "apiVersion": "v2021.05.14.0000",
    "context": "movementPhase",
    "data": {
        "kind": "movementPhaseRequest",
        "movementSelections": [
            {
                "pieceID": "alpha_seeker_01",
                "actionType": "NOOP"
            },
            {
                "pieceID": "alpha_bludger_08",
                "actionType": "PROGRADE"
            },
            {
                "pieceID": "beta_seeker_01",
                "actionType": "RADIAL_IN"
            }
        ]
    }
}
```

#### Response

```json
{
    "apiVersion": "v2021.05.14.0000",
    "context": "movementPhase",
    "data": {
        "kind": "turnInitResponse",
        "gameState": {
            "turnNumber": 0,
            "turnPhase": "movement",
            "goalSectorAlpha": 14,
            "goalSectorBeta": 28,
            "tokenStates": [
                {
                    "pieceID": "alpha_seeker_2",
                    "fuel": 100.0,
                    "role": "seeker",
                    "position": 70,
                    "ammo": 0
                },
                {
                    "pieceID": "alpha_bludger_3",
                    "fuel": 100.0,
                    "role": "bludger",
                    "position": 46,
                    "ammo": 1
                },
                {
                    "pieceID": "alpha_bludger_4",
                    "fuel": 100.0,
                    "role": "bludger",
                    "position": 35,
                    "ammo": 1
                },
                {
                    "pieceID": "beta_seeker_5",
                    "fuel": 100.0,
                    "role": "seeker",
                    "position": 24,
                    "ammo": 0
                },
                {
                    "pieceID": "beta_bludger_6",
                    "fuel": 100.0,
                    "role": "bludger",
                    "position": 48,
                    "ammo": 1
                },
                {
                    "pieceID": "beta_bludger_7",
                    "fuel": 100.0,
                    "role": "bludger",
                    "position": 96,
                    "ammo": 1
                }
            ]
        }
    }
}
```

## 2021.05.14 Example JSON Traffic
Work in progress, the messages are meant to show an implementation of the aforementioned API and what the filled in messages will look like. Biggest changes from the API definitions to this point:
* Modified the data objects to contain arrays of information instead of set references to specific pieces
* Moved kind to the message layer, I can move it into the data, it'd just be adding an extra object between the IJsonObject and the current data objects. I just didn't notice the kind till I was almost done. 
* Added in place holders for mission sectors and turn numbers
**TBD**
* Final parameter names, final enums for position (I'm fine with bludger/seeker, just want to make sure we're keeping that)
* Sync up on context, kind and API versions
* Finalize name of game. Currently it goes by, "Orbital Defender", "Jessica's Game", and "King of the Hill"

***

Created an interactive version of getting example JSON messages for each phase of the client/server talk. 
* R:\MAST\orbital_rescue_game\UNITY\JGame_Json.2021.05.14\

***

### GAME STATE REQUEST
```
{
    "apiVersion": "v2021.05.13.0000",
    "context": "initialization",
    "kind": "gameStateReq"
}
```

### GAME STATE RESPONSE
```
{
    "apiVersion": "v2021.05.13.0000",
    "context": "initialization",
    "kind": "gameStateResp",
    "data": {
        "missionSectorAlphaTBD": 0,
        "missionSectorBetaTBD": 0,
        "turnNumber": 0,
        "tokens": [
            {
                "piece_id": "ALPHA_asset_2",
                "fuel": 100.0,
                "role": "SEEKER",
                "position": 45,
                "num_kinetic_shots": 0
            },
            {
                "piece_id": "ALPHA_nmp_3",
                "fuel": 100.0,
                "role": "BLUDGER",
                "position": 103,
                "num_kinetic_shots": 1
            },
            {
                "piece_id": "ALPHA_nmp_4",
                "fuel": 100.0,
                "role": "BLUDGER",
                "position": 14,
                "num_kinetic_shots": 1
            },
            {
                "piece_id": "BETA_asset_5",
                "fuel": 100.0,
                "role": "SEEKER",
                "position": 51,
                "num_kinetic_shots": 0
            },
            {
                "piece_id": "BETA_nmp_6",
                "fuel": 100.0,
                "role": "BLUDGER",
                "position": 62,
                "num_kinetic_shots": 1
            },
            {
                "piece_id": "BETA_nmp_7",
                "fuel": 100.0,
                "role": "BLUDGER",
                "position": 31,
                "num_kinetic_shots": 1
            }
        ]
    }
}
```
### MOVEMENT PHASE REQUEST
```
{
    "apiVersion": "v2021.05.13.0000",
    "context": "movementPhase",
    "kind": "movementSelection",
    "data": [
        {
            "pieceID": "alpha_asset_01",
            "action": "NOOP"
        },
        {
            "pieceID": "alpha_nmp_08",
            "action": "PROGRADE"
        },
        {
            "pieceID": "beta_asset_01",
            "action": "RADIAL_IN"
        }
    ]
}
```

### MOVEMENT PHASE RESPONSE 
**NOTE:** This is just the game state sent with a new context, kind and probably a higher turn number
```
{
    "apiVersion": "v2021.05.13.0000",
    "context": "movementPhase",
    "kind": "movementResolution",
    "data": {
        "missionSectorAlphaTBD": 0,
        "missionSectorBetaTBD": 0,
        "turnNumber": 0,
        "tokens": [
            {
                "piece_id": "ALPHA_asset_2",
                "fuel": 100.0,
                "role": "SEEKER",
                "position": 61,
                "num_kinetic_shots": 0
            },
            {
                "piece_id": "ALPHA_nmp_3",
                "fuel": 100.0,
                "role": "BLUDGER",
                "position": 92,
                "num_kinetic_shots": 1
            },
            {
                "piece_id": "ALPHA_nmp_4",
                "fuel": 100.0,
                "role": "BLUDGER",
                "position": 60,
                "num_kinetic_shots": 1
            },
            {
                "piece_id": "BETA_asset_5",
                "fuel": 100.0,
                "role": "SEEKER",
                "position": 4,
                "num_kinetic_shots": 0
            },
            {
                "piece_id": "BETA_nmp_6",
                "fuel": 100.0,
                "role": "BLUDGER",
                "position": 77,
                "num_kinetic_shots": 1
            },
            {
                "piece_id": "BETA_nmp_7",
                "fuel": 100.0,
                "role": "BLUDGER",
                "position": 102,
                "num_kinetic_shots": 1
            }
        ]
    }
}
```
### ENGAGEMENT PHASE REQUEST
```
{
    "apiVersion": "v2021.05.13.0000",
    "context": "engagementPhase",
    "kind": "engagementSelection",
    "data": [
        {
            "instigatorID": "alpha_nmp_05",
            "targetID": "alpha_asset_01",
            "actionType": "GUARD"
        },
        {
            "instigatorID": "beta_nmp_14",
            "targetID": "alpha_asset_01",
            "actionType": "COLLIDE"
        }
    ]
}
```
### ENGAGEMENT PHASE RESPONSE
**NOTE:** This has the typical GameState along with the resolution
```
{
    "apiVersion": "v2021.05.13.0000",
    "context": "engagementPhase",
    "kind": "engagementResolution",
    "data": {
        "gameState": {
            "missionSectorAlphaTBD": 0,
            "missionSectorBetaTBD": 0,
            "turnNumber": 0,
            "tokens": [
                {
                    "piece_id": "ALPHA_asset_2",
                    "fuel": 100.0,
                    "role": "SEEKER",
                    "position": 74,
                    "num_kinetic_shots": 0
                },
                {
                    "piece_id": "ALPHA_nmp_3",
                    "fuel": 100.0,
                    "role": "BLUDGER",
                    "position": 56,
                    "num_kinetic_shots": 1
                },
                {
                    "piece_id": "ALPHA_nmp_4",
                    "fuel": 100.0,
                    "role": "BLUDGER",
                    "position": 102,
                    "num_kinetic_shots": 1
                },
                {
                    "piece_id": "BETA_asset_5",
                    "fuel": 100.0,
                    "role": "SEEKER",
                    "position": 67,
                    "num_kinetic_shots": 0
                },
                {
                    "piece_id": "BETA_nmp_6",
                    "fuel": 100.0,
                    "role": "BLUDGER",
                    "position": 26,
                    "num_kinetic_shots": 1
                },
                {
                    "piece_id": "BETA_nmp_7",
                    "fuel": 100.0,
                    "role": "BLUDGER",
                    "position": 93,
                    "num_kinetic_shots": 1
                }
            ]
        },
        "resolutions": [
            {
                "action": "GAURD",
                "instigatorID": "alpha_nmp_12",
                "targetID": "alpha_asset_00",
                "probability": 0.9900000095367432,
                "success": false
            },
            {
                "action": "KINETIC",
                "instigatorID": "beta_nmp_17",
                "targetID": "alpha_nmp_12",
                "probability": 0.33000001311302187,
                "success": true
            },
            {
                "action": "COLLIDE",
                "instigatorID": "beta_nmp_15",
                "targetID": "alpha_asset_00",
                "probability": 0.009999999776482582,
                "success": true
            }
        ]
    }
}
```



## v2021.05.10.0000

+ Adding top-level `context` name to specify requests instead of `data.kind` which can vary between request and response
+ Adding top-level `apiVersion` name to specify version of PyUnity JSON API currently in use


### Movement Phase Request

+ Unity front-end I/O client sends request to Python back-end game server to update the game state based on a set of piece movment actions selected on the Unity front end

``` 
"apiVersion": "v2021.05.10.0000",
"context": "movementPhase",
"data": {
    "kind": "movementSelection",  // reserved property name. value declares this is a movement selection
    <piece_id_0>: {             // unique string identifying piece
        "actionType": <string> // selected action type for piece: noop, prograde, retrograde, radial_in, radial_out
    },
    <piece_id_1>: {             
        "actionType": <string>
    },
    ...                         // one entry for each piece
}
```

### Movement Phase Response

+ Python back-end game server updates the game state based on movement selections and responds with the new game state

```
"apiVersion": "v2021.05.10.0000",
"context": "movementPhase",
"data": {
    "kind": "gameState",        // reserved property name. value declares this is a game state object
    <piece_id_0>: {             // unique string identifying piece
        "fuel": <float>,        // amount of fuel piece has remaining
        "role": <string>,       // role or type of piece (mission): seeker, bludger
        "position": <integer>   // position, i.e. sector, on game board where piece is located
    },
    <piece_id_1>: {
        "fuel": <float>,
        "role": <string>,
        "position": <integer>
    },
    ...                         // one entry for each piece 
}
```

### Enagement Phase Request

+ Unity front-end I/O client sends request to Python back-end game server to update the game state based on a set of engagement actions selected on the Unity front end

``` 
"apiVersion": "v2021.05.10.0000",
"context": "engagementPhase",
"data": {
    "kind": "engagementSelection",  // reserved property name. value declares this is an engagement selection
    <piece_id_0>: {             // unique string identifying piece
        "actionType": <string>, // selected action type for piece: noop, guard, shoot, collide
        "targetID": <string>,   // unique ID of piece to target. left empty for non-targeted actions like movement
        "probability": <float>  // probability of action success. left empty for non-probabilistic actions like movement
    },
    <piece_id_1>: {             
        "actionType": <string>, 
        "targetID": <string>,   
        "probability": <float>  
    },
    ...                         // one entry for each piece
}
```

### Enagement Phase Response

+ Python back-end game server updates the game state based on engagment selections and responds with the new game state AND engagement resolution sequence

``` 
"apiVersion": "v2021.05.10.0000",
"context": "engagementPhase",
"data": {
    "kind": "gameState",        // reserved property name. value declares this is a game state object
    <piece_id_0>: {             // unique string identifying piece
        "fuel": <float>,        // amount of fuel piece has remaining
        "role": <string>,       // role or type of piece (mission): seeker, bludger
        "position": <integer>   // position, i.e. sector, on game board where piece is located
    },
    <piece_id_1>: {
        "fuel": <float>,
        "role": <string>,
        "position": <integer>
    },
    ...,
    "items": [
        {"actionType": <string>, "attackerID": <string>, "targetID": <string>, "guardianID": <string>, "probability": <float>, "success": <bool>},
        {"actionType": <string>, "attackerID": <string>, "targetID": <string>, "guardianID": <string>, "probability": <float>, "success": <bool>},
        ...
    ]
}
```

## v2021.05.07.0000

+ Remove "gamePhase" by creating new kinds for movement selection and engagement selection

### Game State

``` 
"data": {
    "kind": "gameState",        // reserved property name. value declares this is a game state object
    <piece_id_0>: {             // unique string identifying piece
        "fuel": <float>,        // amount of fuel piece has remaining
        "role": <string>,       // role or type of piece (mission): seeker, bludger
        "position": <integer>   // position, i.e. sector, on game board where piece is located
    },
    <piece_id_1>: {
        "fuel": <float>,
        "role": <string>,
        "position": <integer>
    },
    ...                         // one entry for each piece 
}
```

### Movement Action Selection

``` 
"data": {
    "kind": "movementSelection",  // reserved property name. value declares this is a movement selection
    <piece_id_0>: {             // unique string identifying piece
        "actionType": <string> // selected action type for piece: noop, prograde, retrograde, radial_in, radial_out
    },
    <piece_id_1>: {             
        "actionType": <string>
    },
    ...                         // one entry for each piece
}
```

### Enagement Action Selection 

``` 
"data": {
    "kind": "engagementSelection",  // reserved property name. value declares this is an engagement selection
    <piece_id_0>: {             // unique string identifying piece
        "actionType": <string>, // selected action type for piece: noop, guard, shoot, collide
        "targetID": <string>,   // unique ID of piece to target. left empty for non-targeted actions like movement
        "probability": <float>  // probability of action success. left empty for non-probabilistic actions like movement
    },
    <piece_id_1>: {             
        "actionType": <string>, 
        "targetID": <string>,   
        "probability": <float>  
    },
    ...                         // one entry for each piece
}
```

### Engagement Resolution Sequence

``` 
"data": {
    "kind": "engagementResolution",  // reserved property name. value declares this is an engagement resolution sequence
    "items": [
        {"type": <string>, "attacker": <string>, "target": <string>, "guardian": <string>, "prob": <float>, "success": <bool>},
        {"type": <string>, "attacker": <string>, "target": <string>, "guardian": <string>, "prob": <float>, "success": <bool>},
        ...
    ]
}
```

## v2021.05.03.0000

Referencing Google's JSON style guide: https://google.github.io/styleguide/jsoncstyleguide.xml

### Game State

``` 
"data": {
    "kind": "gameState",        // reserved property name. value declares this is a game state object
    "gamePhase": <string>,      // string describing game phase: movement, engagement, drift
    <piece_id_0>: {             // unique string identifying piece
        "fuel": <float>,        // amount of fuel piece has remaining
        "role": <string>,       // role or type of piece (mission): seeker, bludger
        "position": <integer>   // position, i.e. sector, on game board where piece is located
    },
    <piece_id_1>: {
        "fuel": <float>,
        "role": <string>,
        "position": <integer>
    },
    ...                         // one entry for each piece 
}
```

### Action Selection

``` 
"data": {
    "kind": "actionSelection",  // reserved property name. value declares this is an action selection object
    "gamePhase": <string>,      // string describing game phase: movement, engagement, drift
    <piece_id_0>: {             // unique string identifying piece
        "actionType": <string>, // selected action type for piece: noop, prograde, retrograde, radial_in, radial_out, guard, shoot, collide
        "targetID": <string>,   // unique ID of piece to target. left empty for non-targeted actions like movement
        "probability": <float>  // probability of action success. left empty for non-probabilistic actions like movement
    },
    <piece_id_1>: {             
        "actionType": <string>, 
        "targetID": <string>,   
        "probability": <float>  
    },
    ...                         // one entry for each piece
}
```

### Engagement Resolution Sequence

``` 
"data": {
    "kind": "engagementResolutionSequence",  // reserved property name. value declares this is an engagement resolution sequence
    "gamePhase": "engagement",  // string describing game phase which is engagement for this kind of data
    "items": [
        {"type": <string>, "attacker": <string>, "target": <string>, "guardian": <string>, "prob": <float>, "success": <bool>},
        {"type": <string>, "attacker": <string>, "target": <string>, "guardian": <string>, "prob": <float>, "success": <bool>},
        ...
    ]
}
```

