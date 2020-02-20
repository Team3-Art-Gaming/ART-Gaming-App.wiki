#Map String
Maps will be a maximum of 256x256 tiles. They will be stored as a string of carefully crafted hex values using blocks of 7 characters. 3 for the package number (4096 max packages), 3 for the part number(4096 max parts), and 1 for its rotation and visibility(1,2,3,4 for rotation times 1 for not lit times 2 for lit). As an example of a 4x2 map using only pieces from module set 255 (FF in HEX) and N as a null space with no module piece. A single N will denote the pace is empty and the map reader will move on to the next character.
## NN0FF00000FF0A31N0FF08820FF0A33N
On the top row from left to right, there is no piece then no piece then piece 0 with no rotation and then piece 163 with 90deg rotation. On the second row from left to right there is no piece then piece 136 with 180 rotation, then piece 163 with 270deg rotation then no piece.

# DB
Here is a link to what the tables will look like on the DB.
https://docs.google.com/spreadsheets/d/1hT3d5UNPkyklcSWs1kY-NEkTwpoYLhCjeNDBUs_uwy8/edit?usp=sharing