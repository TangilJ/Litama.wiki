Documentation for Litama, a server for the Onitama board game.
   - Found at https://litama.herokuapp.com
   - Source code at https://github.com/TheBlocks/Litama

See the end of this document for a Python client example.

## Connecting

Connect to the server at `wss://litama.herokuapp.com` using Websockets. Note that you can also use the `ws` protocol instead of `wss`, but your connection will not be secure.

After connecting, you will be able to send commands and receive data from the server.

## Commands

All responses by the server are in JSON format.
- All responses contain a `"messageType"` key (string value) which tells you what the server is responding to or sending.
- All responses contain a `"success"` key (bool value) which tells you if the command you sent was successful.
- All responses contain a `"matchId"` key (string value) so that you know which game it is responding to. This allows you to play concurrent games over the same Websocket connection.
- Responses from unsuccessful commands (when `"success"` is `false`) have a `"message"` key that tells you what the error was.

Possible values for these keys:
- `"messageType"` (string) - `"create"`, `"join"`, `"state"`, `"move"`, `"invalid"`
    - Note that a `messageType` of value `"invalid"` indicates that the command you sent was not recognised by the server
- `"success"` (bool) - `true`, `false`
- `"message"` (string) - `"Invalid command sent"`, `"Match not found"`, `"Not allowed to join"`, `"Game ended"`, `""Token is incorrect"`, `"'move' or 'card' not given properly"`, `"Cannot move opponent's pieces or empty squares"`, `"Invalid move"`


### `create` - Create a game
Format: `create`

When you use this command, you will automatically be subscribed to all future game state broadcasts of this game. There is no immediate game state response from the server after the `create` command, but the game state will be broadcast when someone joins the game.

Return:
- `matchId` (string) - You must give this ID to your opponent so that they can connect to the game.
- `token` (string) - Use this token to make moves during the game. Do not share this.
- `color` (string) - Your assigned color for the game. Whenever a `"state"` message is broadcast it will contain data on whose turn it is, therefore you don't need to keep track of card colors.
    - Can be either `"blue"` or `"red"`

Example of success:
```
> create
>>> {"messageType":"create","success":true,"matchId":"5f9c4830fdf7a8b7117af8d3","token":"iiXBRBrH1ESlwAQYR4FiEiTcMnHFiZ2P","color":"blue"}
```

### `join` - Join a game
Format: `join [matchId]`

When you use this command, you will automatically be subscribed to all future game state broadcasts of this game.

After a successful join, you will receive 2 messages from the server: one to confirm the join and one which broadcasts the state seeing as the game has started.

Return:
- `token` (string) - Same as `create` command.
- `color` (string) - Same as `create` command.

Example of success:
```
> join 5f9d82a4e43e65bf680cb1c2
>>> {"messageType":"join","success":true,"matchId":"5f9d82a4e43e65bf680cb1c2","token":"dSOggJ9H5oOobB7JzAT6RHp0td98J5Cf","color":"blue"}
>>> {"messageType":"state","success":true,"matchId":"5f9d82a4e43e65bf680cb1c2","currentTurn":"blue","cards":{"blue":["dragon","ox"],"red":["elephant","crane"],"side":"rabbit"},"startingCards":{"blue":["dragon","ox"],"red":["elephant","crane"],"side":"rabbit"},"moves":[],"board":"1121100000000000000033433","gameState":"in progress","winner":"none"}
```

Examples of failure:
```
> join 5f9c44affdf7a8b7117af8d1
>>> {"messageType":"join","success":false,"matchId":"5f9c44affdf7a8b7117af8d1","message":"Not allowed to join"}

> join NotARealMatchID
>>> {"messageType":"join","success":false,"matchId":"NotARealMatchID","message":"matchId was in an incorrect format"}

> join 5f9c44affdf7a8b7117aaaaa
>>> {"messageType":"join","success":false,"matchId":"5f9c44affdf7a8b7117aaaaa","message":"Match not found"}
```

### `state` - Get the game state for a game
Format: `state [matchId]`

Note that you will get these types of messages even when you do not sent a command for them. This is because `create`, `join`, and `spectate` automatically subscribe you to these messages, so you receive these whenever the game state changes.

Return:
- `currentTurn` (string) - Either `"blue"` or `"red"` and indicates who must make the next move.
- `cards` (JSON object containing string and 2 string arrays) - Contains the cards in play for each player and on the side.
- `startingCards` - Same as `cards` but for the cards at the start of the game.
- `moves` (string array) - Contains all the moves that have been made. Moves are in `"move:card"` format. E.g. `"e1d1:boar"`
- `board` (string) - String representation of the current board. The leftmost digit is blue side. Each number represents a differnt piece, where 0 = no piece, 1 = blue student, 2 = blue master, 3 = red student, 4 = red master.
- `gameState` (string) - Either `"waiting for player"` (when only 1 player has joined), `"in progress"`, or `"ended"`.
- `winner` (string) - Either `"blue"`, `"red"`, or `"none"`.

Example of success:
```
> state 5f9c44affdf7a8b7117af8d1
>>> {"messageType":"state","success":true,"matchId":"5f9c44affdf7a8b7117af8d1","currentTurn":"red","cards":{"red":["boar","rooster"],"blue":["rabbit","frog"],"side":"ox"},"startingCards":{"blue":["ox","frog"],"red":["boar","rooster"],"side":"rabbit"},"moves":["a3b3:ox"],"board":"1101100200000000000033433","gameState":"in progress","winner":"none"}
```

Example of failure:
```
> state NotARealMatchID
>>> {"messageType":"state","success":false,"matchId":"NotARealMatchID","message":"matchId was in an incorrect format"}
```

### `move` - Make a move on the board
Format: `move [matchId] [token] [move] [card]`

- For `[move]`, letters are used for rows and numbers are used for columns. This is contrary to chess, but it seems that this is the standard for Onitama.
-  `[card]` must be in lowercase.

The server responds to this command with a confirmation that the move was made. If you are on a connection that has been subscribed to the game state (i.e. you sent a `create`, `join`, or `spectate` command), you will receive the game state as well.

Example of success:
```
> move 5f9c44affdf7a8b7117af8d1 MREg1OxDD0a9tMKKFQWXNuQUSAtajNcs a2b2 ox
>>> {"messageType":"move","success":true,"matchId":"5f9c44affdf7a8b7117af8d1"}
```

Example of failure:
```
> move 5f9c44affdf7a8b7117af8d1 MREg1OxDD0a9tMKKFQWXNuQUSAtajNcs a2b2 ox
>>> {"messageType":"move","success":false,"matchId":"5f9c44affdf7a8b7117af8d1","message":"Cannot move opponent's pieces or empty squares"}

> move aaaaaaaaadf7a8b7117af8d1 MREg1OxDD0a9tMKKFQWXNuQUSAtajNcs a2b2 ox
>>> {"messageType":"move","success":false,"matchId":"aaaaaaaaadf7a8b7117af8d1","message":"Match not found"}

> move 5f9c649cd75ed462061862fc NotARealToken a5b3 dragon
>>> {"messageType":"move","success":false,"matchId":"5f9c649cd75ed462061862fc","message":"Token is incorrect"}
```

### `spectate` - Subscribe to a game's state broadcasts
Format: `spectate [matchId]`

This command subscribes you to all future game state broadcasts of this game. This is useful as a spectator or if you lose the original connection to the server and need to be notified on game states on a new connection.

After a successful spectate command, you will receive 2 messages from the server: one to confirm the spectate command and one which broadcasts the current game state.

Example of success:
```
> spectate 5f9d7fab5fdaca4380f7ae91
>>> {"messageType":"spectate","success":true,"matchId":"5f9d7fab5fdaca4380f7ae91"}
>>> {"messageType":"state","success":true,"matchId":"5f9d7fab5fdaca4380f7ae91","currentTurn":"blue","cards":{"blue":["boar","crab"],"red":["elephant","rabbit"],"side":"dragon"},"startingCards":{"blue":["boar","crab"],"red":["dragon","rabbit"],"side":"elephant"},"moves":["e3d1:dragon"],"board":"1121100000000004000003433","gameState":"in progress","winner":"none"}
```

Example of failure:
```
> spectate NotARealMatchID
>>> {"messageType":"spectate","success":false,"matchId":"NotARealMatchID","message":"matchId was in an incorrect format"}

> spectate aaaaaaaaadf7a8b7117af8d1
>>> {"messageType":"join","success":false,"matchId":"aaaaaaaaadf7a8b7117af8d1","message":"Match not found"}
```

## Python client
Here is a Python client to test out the server. Note that you need to press enter whenever you are expecting multiple server responses (i.e. after a `create`, `join`, `move`, or `spectate` command).

```python
import asyncio
import websockets

async def litama():
    uri = "wss://litama.herokuapp.com"
    async with websockets.connect(uri) as websocket:
        while True:
            sent = input("> ")
    
            # Press enter to just wait for the server's next response instead of sending anything
            # This is useful when you get multiple responses for a single command.
            # I.e. After sending a create, join, move, or spectate command.
            if sent != "":
                await websocket.send(sent)

            received = await websocket.recv()
            print(f">>> {received}")
            

asyncio.get_event_loop().run_until_complete(litama())
```