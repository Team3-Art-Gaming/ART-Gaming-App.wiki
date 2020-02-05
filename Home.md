Welcome to the ART-Gaming-App wiki!

# Overview:
This project sets out to create an augmented reality tabletop roleplaying environment that players can use along with their favorite pen and paper role-playing games. Using a custom app on their phones and a special headset, players will be able to see virtual terrains, dungeons, towns, monsters, NPCs, and their own characters overlayed on any real-world table.
The project has three distinct components that must work in tandem to produce this final result. The phone app that will display the images, a tablet app that will allow for control of the pieces, and a backend that will coordinate the two. In addition, a website will allow for the purchase of scenery packs and pawns as well as give a place for creating custom scenery layouts.

# Website (React):
## Buy Scenery, Create custom maps, add friends, launch map.
Everything begins from the website. The website will allow a GM to purchase scenery module packs made of pieces meant to fit together in multiple ways and layout precisely on a grid. Once purchased the DM can go to a scenery layout screen. On that screen, he/she can use 2d icons of the scenery pieces to layout a custom map. Once a map has been saved as a text file on the remote server, the DM can at any time launch the map. When launching a game the site will ask which of his\her friends should be allowed access to the game.

# NOTE: 
Maps can be stored as a string of carefully crafted hex values using blocks of 5 characters. 2 for the package number, 2 for the part number, and 1 for its rotation. This only works if the maps are a fixed maximum size. As an example of a 4x2 map using only pieces from module set 255 (FF in HEX) and N as a null space with no module piece. 
## NNFF000FFA31NFF882FFA33N
On the top row from left to right, there is no piece then no piece then piece 0 with no rotation and then piece 163 with 90deg rotation. On the second row from left to right there is no piece then piece 136 with 180 rotation, then piece 163 with 270deg rotation then no piece.

# Database (Unkown):
Main Database: Username, Password, Friends, Purchased Packs, Created Map IDs

# Phone App(Unity with Vuforia):
On first time startup, the app will request a login and sync itself with the website account. It will then ask if he player would like to join a game they are currently invited to or display "no active games" and present a check again button. Once logged into a game the app will request from the server a list of module packs used in this map and download any not already in local storage. Once it has all the module packs it will request the current view from the backend. This current view will a list of module pieces, their offset from an origin point and their rotation(90deg increments only). Using that information it will piece together a 3D model and display it to the user.

# Tablet Control App (React Native or Unity):
## This will only be used as a last resort. Hopefully, virtual buttons or a cheap simple handheld controller will suffice for controlling the map and players during games.
On openning the app will request login information to sync with a users account. During gameplay if the user is a GM the app will allow him\her to move the view area (total area displayed on the board), make pieces inside that viewing area visible or invisible, move all pawns and spring traps. If the user is a player it will only allow him\her to move their own pawn.
## Ideas for controlling with simple controller. 
I have a small one-hand controller that is cheap and simple to connect to phones. Search "VR Glasses Bluetooth Remote Controller" on amazon to find them for $5. It has a d-pad and 4 buttons. one button could cycle through controlling the view port, the viewable pieces, the pawns and the traps. One button can be the activate and deactivate button. Then you just cycle to the type of thing you want to control, use the D-Pad to move between the things of that type available, activate it, move it to where you want it and deactivate it. This would require being able to move objects in AR at 30fps which should be possible but needs testing.