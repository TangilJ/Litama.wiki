# Litama Communication Protocol

Documentation for Litama, a server for the Onitama board game.

- Found at https://litama.herokuapp.com
- Source code at https://github.com/TheBlocks/Litama

See the end of this document for a Python client example.

## Connecting

Connect to the server at `wss://litama.herokuapp.com` with WebSocket. Note that you can also use the `ws` protocol instead of `wss`, but your connection will not be secure.

After connecting, you will be able to send commands and receive data from the server.

## Commands

### `create` - Create a game

Format: `create`

When you use this command, you will automatically be subscribed to all future game state broadcasts of this game. There is no immediate game state response from the server after the `create` command, but the game state will be broadcast when someone joins the game.

Example: `create`

### `join` - Join a game

Format: `join [matchId]`

When you use this command, you will automatically be subscribed to all future game state broadcasts of this game.

After a successful join, you will receive 2 messages from the server: one to confirm the join and one which broadcasts the state seeing as the game has started.

Example: `join 5fa04e6ec83ffd1ff3e70217`

### `state` - Get the game state for a game

Format: `state [matchId]`

Request the state of the game. This usually not required, because `create`, `join`, and `spectate` automatically subscribe you to receive the state message whenever the game state changes.

Example: `state 5fa04e6ec83ffd1ff3e70217`

### `move` - Make a move on the board

Format: `move [matchId] [token] [move] [card]`

- For `[move]`, letters are used for rows and numbers are used for columns. This is contrary to chess, but it seems that this is the standard for Onitama.
- `[card]` must be in lowercase.

The server responds to this command with a confirmation that the move was made. If you are on a connection that has been subscribed to the game state (i.e. you sent a `create`, `join`, or `spectate` command), you will receive the game state as well.

Example: `move 5fa04e6ec83ffd1ff3e70217 DpEI2fMXGur0yKKLPljlLjrbDegn53RN a1b1 crab`

### `spectate` - Subscribe to a game's state broadcasts

Format: `spectate [matchId]`

This command subscribes you to all future game state broadcasts of this game. This is useful as a spectator or if you lose the original connection to the server and need to be notified on game states on a new connection.

After a successful spectate command, you will receive 2 messages from the server: one to confirm the spectate command and one which broadcasts the current game state.

Example: `spectate 5fa04e6ec83ffd1ff3e70217`

## Server Responses

All responses by the server are in JSON format.

- All responses contain a `"messageType"` key (string value) which tells you what the server is responding to or sending, as well as what you should expect in the message.
- All responses contain a `"matchId"` key (string value) so that you know which game it is responding to. This allows you to play concurrent games over the same Websocket connection. Note that the matchId does not always have to be valid. For example, when trying to join a game with an invalid match id, the error message will use the id you sent.

The possible values for `"messageType"` are:

- `"create"`
- `"join"`
- `"state"`
- `"move"`
- `"spectate"`
- `"error"`

These mirror the commands because a reply is sent in response to a command. The messageType of the reply will almost always be the same as the command you just used (exceptions include error and state messages). The format of each is described below.

### create

Fields:

- `messageType` (string)
- `matchId` (string) - You must give this ID to your opponent so that they can connect to the game.
- `token` (string) - Use this token to make moves during the game. Do not share this.
- `color` (string) - Your assigned color for the game. Whenever a `"state"` message is broadcast it will contain data on whose turn it is, therefore you don't need to keep track of card colors. Can be either `"blue"` or `"red"`

Example:

```json
{
    "messageType": "create",
    "matchId": "5f9e0312cf7016b31ea197c0",
    "token": "waN5rQjbbZJcPs4QuejoApUqDzcqcPSe",
    "color": "blue"
}
```

### join

Fields:

- `messageType` (string)
- `matchId` (string) - The id of the match that you just joined.
- `token` (string) - Same as `create` command.
- `color` (string) - Same as `create` command.

Example

```json
{
    "messageType": "join",
    "matchId": "5f9e0312cf7016b31ea197c0",
    "token": "DpEI2fMXGur0yKKLPljlLjrbDegn53RN",
    "color": "red"
}
```

### state

Fields:

- `messageType` (string)
- `matchId` (string)
- `currentTurn` (string) - Either `"blue"` or `"red"` and indicates who must make the next move.
- `cards` (JSON object containing string and 2 string arrays) - Contains the cards in play for each player and on the side.
- `startingCards` - Same as `cards` but for the cards at the start of the game.
- `moves` (string array) - Contains all the moves that have been made. Moves are in `"move:card"` format. E.g. `"e1d1:boar"`
- `board` (string) - String representation of the current board. The leftmost digit is blue side. Each number represents a differnt piece, where 0 = no piece, 1 = blue student, 2 = blue master, 3 = red student, 4 = red master.
- `gameState` (string) - Either `"waiting for player"` (when only 1 player has joined), `"in progress"`, or `"ended"`.
- `winner` (string) - Either `"blue"`, `"red"`, or `"none"`.

Example:

```json
{
    "messageType": "state",
    "matchId": "5f9e0312cf7016b31ea197c0",
    "currentTurn": "red",
    "cards": {
        "red": ["tiger", "crane"],
        "blue": ["crab", "ox"],
        "side": "elephant"
    },
    "startingCards": {
        "blue": ["crab", "elephant"],
        "red": ["tiger", "crane"],
        "side": "ox"
    },
    "moves": ["a1b2:elephant"],
    "board": "1021101000000000000033433",
    "gameState": "in progress",
    "winner": "none"
}
```

### move

Just replies to let you know it succeeded.

Fields:

- `messageType` (string)
- `matchId` (string)

Example:

```json
{
    "messageType": "move",
    "matchId": "5f9e0312cf7016b31ea197c0"
}
```

### spectate

Just replies to let you know it succeeded.

Fields:

- `messageType` (string)
- `matchId` (string)

Example:

```json
{
    "messageType": "spectate",
    "matchId": "5f9e0312cf7016b31ea197c0"
}
```

### error

- `messageType` (string)
- `matchId` (string)
- `error` (string) - An error message. One of `"Invalid command sent"`, `"Match not found"`, `"Not allowed to join"`, `"Game ended"`, `"Token is incorrect"`, `"'move' or 'card' not given properly"`, `"Cannot move opponent's pieces or empty squares"`, or `"Invalid move"`.
- `command` (string) - Shows which command this error is a response to

Example:

```json
{
    "messageType": "error",
    "matchId": "5f9e0312cf7016b31ea197c0",
    "error": "Invalid move",
    "command": "move"
}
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
