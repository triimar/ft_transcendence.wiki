**The JSON message is processed in the recieve function of Class Consumer**
**`async def receive(self, text_data)`**

```python
#sample redis data
#List[dict]
room_data = [
    {
        "room_id": "example_room_1",
        "avatars": [
            {"player_id": "example_player_id_1", "player_emoji": "233", "player_bg_color": "ff0000"},
            {"player_id": "example_player_id_2", "player_emoji": "234", "player_bg_color": "ffff00"},
            {"player_id": "example_player_id_3", "player_emoji": "235", "player_bg_color": "00ff00"}
        ],
        "max_player": 3
    },
    {
        "room_id": "example_room_2",
        "avatars": [
            {"player_id": "example_player_id_4", "player_emoji": "236", "player_bg_color": "0000ff"},
            {"player_id": "example_player_id_5", "player_emoji": "237", "player_bg_color": "ff00ff"},
            {"player_id": "example_player_id_6", "player_emoji": "238", "player_bg_color": "00ffff"}
        ],
        "max_player": 5
    }
]
```

# Lobby Page
## when the user lands on the lobby page
```python
{"type": "init", "player_id": player_id} #get from frontend to indicate which client is related to this consumer
{"type": "ack_init", "rooms": room_list} #broadcast to frontend to list all the rooms which should be the following:
# room_list: List[dict]
room_data = [
    {
        "room_id": "example_room_1",
        "avatars": [
            {"player_id": "example_player_id_1", "player_emoji": "233", "player_bg_color": "ff0000"},
            {"player_id": "example_player_id_2", "player_emoji": "234", "player_bg_color": "ffff00"},
            {"player_id": "example_player_id_3", "player_emoji": "235", "player_bg_color": "00ff00"}
        ],
        "max_player": 3
    },
    {
        "room_id": "example_room_2",
        "avatars": [
            {"player_id": "example_player_id_4", "player_emoji": "236", "player_bg_color": "0000ff"},
            {"player_id": "example_player_id_5", "player_emoji": "237", "player_bg_color": "ff00ff"},
            {"player_id": "example_player_id_6", "player_emoji": "238", "player_bg_color": "00ffff"}
        ],
        "max_player": 5
    }
]

```

## when the user joins the room
```python
{"type": "join_room", "room_id": room_id, "player_id": player_id} #to indicate who joins which room
{"type": "ack_join_room", "room_data": room_list} #same as the previous, broadcast room_list to frontend.
```
## when the room owner click ADD ROOM button
```python
{"type": "join_room", "room_id": room_id, "player_id": player_id} #to indicate who creates which room
# updata room_data
{"type": "ack_join_room", "room_data": room_list} #same as the previous, broadcast room_list to frontend.
```
# Room Page
# Game Page
## Server event
```
{"type": "game_start", "player1_look": ["._.", "green"], "player2_look": ["0-0", blue]}
{"type": "game_restart", "v": [3, 1]}
{"type": "game_bounce", "cd": [9.1, 10], "v": [5, 2.1]}
{"type": "game_score", "winner": "player1", "score": [4, 6]}
{"type": "game_end", "winner": "player1"}
```
## Client event
```
{"type": "game_paddle_move", "paddle": "left", "y": 50}

```