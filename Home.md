Welcome to the ART-Gaming-App wiki!

# Overview:
This project sets out to create an augmented reality tabletop roleplaying environment that players can use along with their favorite pen and paper role-playing games. Using a custom app on their phones and a special headset, players will be able to see virtual terrains, dungeons, towns, monsters, NPCs, and their own characters overlayed on any real-world table.
The project uses Unity to facilitate users creating maps, finding friends, inviting them to join games and viewing the virtual display. A handheld controller will allow for allow for interaction with the virtual terrain. A backend database will store information about friendships, custom maps, and current games. Node.js will be used to coordinate the app with the DB.

# Database (Unkown):
Main Database: Username, Password, Friends, Purchased Packs, Created Map IDs

# Phone App(Unity with Vuforia):
On first time startup, the app will request a login and sync itself with the website account. It will then ask if he player would like to join a game they are currently invited to or display "no active games" and present a check again button. Once logged into a game the app will request from the server a list of module packs used in this map and download any not already in local storage. Once it has all the module packs it will request the current view from the backend. This current view will a list of module pieces, their offset from an origin point and their rotation(90deg increments only). Using that information it will piece together a 3D model and display it to the user.

## Controlling with simple controller. 
### DM
The DM will be able to see an arrow hovering over the map that no one else can see. He will be able to move that arrow with a D-Pad. Above the arrow will be an icon indicating the type of peices it is currently set to interact with. One button on the controller will cycle through the different types of pieces the DM can interact with. When the arrow is over a piece of the currently selected type it will highlight. Pressing another button on the control will grab the piece. The DM can then move it around. When he is done making all the changes. He will press and hold another button to send the changes to the server. 
### Players
The players will only have control of their own piece. Moving the Dpad will automatically move their piece. Pressing and holding a button on the controller will send the pieces new position to the server.

# Calls To The Back End.
## Home Screen:
### New Friend / Active Game?
Every 15 seconds while the home screen is open the app will ask for an update. The server should return a list of active game the user is invited to as well as the latest unanswered friend request. (This is a lot of wasted data if it is sending he same info over and over. Can the server\DB keep track of what info it has already given the front end?)
### Accept/Deny Friend Request?
The user will be able to accept or deny friend requests
### Join a game
The user shall be able to accept an invitation to a game in progress.
## Friend screen
### Get friends
On entering the friends screen the app will request a list of current friends.
### Search for user
The user can search for a specific username. If that name is in the DB the server should return true otherwise it should return false.
### Request friend
The app can send a name it knows to be in the DB and request a friendship. The DB should store this request to be sent to the other person the next time their home screen pings.
### Remove friend
The app can send the name of a current friend to be removed. The DB should remove the friendship from both users.
## Profile Screen
### Update profile
The app will send an in-game name and character id to be stored and used whenever entering a game.
## Map Screen
### New Map
The app will send a name when requesting a new map be made. A blank entry with that name and a unique id should be made in the maps DB
### Launch Game
The app will send a map name when requesting a game be set to active. A unique active game key should be generated and sent back to facilitate further communications about this active game. In addition the entire map layout should be sent to the DM and a hashcode for the current setup should be generated and shared.
## Invite Friends Screen
### Send invite
The app can send a user name and active game key to invite players to a game.
## AR - DM
### Set state of map
When the DM clicks the set button the app will send the current state of the viewport, visible rooms, creatures and players. The DB will record these as the new state of the board and generate a new hashcode which it will store and return to the DM.
## AR - Player
### Set state of player
When the player clicks the set button the app will send the new position of his character. The DB will store this new info and generate a new hashcode for the state of the map.
## AR - Everyone
### Constant Ping
The app will ping every 15 seconds with what it believes is the current hashcode of the level.  If the hashcode has changed the state will be returned to the app.  