Welcome to the ART-Gaming-App wiki!

# Overview:
This project sets out to create an augmented reality tabletop roleplaying environment that players can use along with their favorite pen and paper role-playing games. Using a custom app on their phones and a special headset, players will be able to see virtual terrains, dungeons, towns, monsters, NPCs, and their own characters overlayed on any real-world table.
The project uses Unity to facilitate users creating maps, finding friends, inviting them to join games and viewing the virtual display. A handheld controller will allow for allow for interaction with the virtual terrain. A backend database will store information about friendships, custom maps, and current games. Node.js will be used to coordinate the app with the DB.

# Database (Unkown):
<a href="https://github.com/Team3-Art-Gaming/Server/wiki/Database">Database Wiki</a>

# Phone App(Unity with Vuforia):
On first time startup, the app will request a login and sync itself with the website account. It will then ask if he player would like to join a game they are currently invited to or display "no active games" and present a check again button. Once logged into a game the app will request from the server a list of module packs used in this map and download any not already in local storage. Once it has all the module packs it will request the current view from the backend. This current view will a list of module pieces, their offset from an origin point and their rotation(90deg increments only). Using that information it will piece together a 3D model and display it to the user.

## Controlling with simple controller. 
### DM
The DM will be able to see an arrow hovering over the map that no one else can see. He will be able to move that arrow with a D-Pad. Above the arrow will be an icon indicating the type of peices it is currently set to interact with. One button on the controller will cycle through the different types of pieces the DM can interact with. When the arrow is over a piece of the currently selected type it will highlight. Pressing another button on the control will grab the piece. The DM can then move it around. When he is done making all the changes. He will press and hold another button to send the changes to the server. 
### Players
The players will only have control of their own piece. Moving the Dpad will automatically move their piece. Pressing and holding a button on the controller will send the pieces new position to the server.  