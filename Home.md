Welcome to the ART-Gaming-App wiki!

Overview:
This project sets out to create an augmented reality tabletop roleplaying environment that players can use along with their favorite pen and paper role-playing games. Using a custom app on their phones and a special headset, players will be able to see virtual terrains, dungeons, towns, monsters, NPCs, and their own characters overlayed on any real-world table.
The project has three distinct components that must work in tandem to produce this final result. The phone app that will display the images, a tablet app that will allow for control of the pieces, and a backend that will coordinate the two. In addition, a website will allow for the purchase of scenery packs and pawns as well as give a place for creating custom scenery layouts.

Website (React):
Buy Scenery, Create custom maps, add friends, launch map.
Everything begins from the website. The website will allow a GM to purchase scenery module packs made of pieces meant to fit together in multiple ways and layout precisely on a grid. Once purchased the DM can go to a scenery layout screen. On that screen, he/she can use 2d icons of the scenery pieces to layout a custom map. Once a map has been saved, the DM can at any time launch the map. When launching a game the site will ask which of his\her friends should be allowed access to the game.

Database (Unkown):
Main Database: Username, Password, Friends, Purchased Packs, Created Map IDs,
Map Databases: 

Phone App(Unity with Vuforia):
On first time startup, the app will request a login and sync itself with the website account. It will then ask if he player would like to join a game they are currently invited to or display "no active games" and present a check again button. Once logged into a game the app will request from the server a list of module packs used in this map and download any not already in local storage. Once it has all the module packs it will request the current view from the backend. This current view will a list of module pieces, their offset from an origin point and their rotation(90deg increments only). Using that information it will piece together a 3D model and display it to the user.