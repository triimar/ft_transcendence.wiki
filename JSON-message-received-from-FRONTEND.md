**The JSON message is processed in the recieve function of Class Consumer**
**`async def receive(self, text_data)`**
# Lobby Page
## when the user lands on the lobby page
```
{"type": "init", "player_id": player_id} #get from frontend to indicate which client is related to this consumer
{"type": "ack_init", "rooms": room_list} #sent to frontend to list all the rooms
```
## when the user joins the room
```
{"type": "join_room", "room_id": room_id} #to indicate the which room the client wants to join
{"type": "ack_join_room", "rooms": room_list}
```
## when the room owner 
# Room Page
# Game Page