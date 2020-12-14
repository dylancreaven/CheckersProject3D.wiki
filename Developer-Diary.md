
# Mobile Application Development 3 Project
***
### Grace Keane - G00359990 (Game Designer)
### Dylan Creaven- G00354442 (Game Developer)
***
A Checkers Board-Game made in Unity
Introduction

This Developer Diary reports the development a 3D Checkers board-game made in Unity This Game was designed by another student and it is being developed by me. 
#### For this Development Diary I will attempt to update at weekly increments, but may miss updates by day or two depending on my other workloads that day, or depending on amount of work done for the project that week. If i don't make any process on the game then no need to update.

### Game Implementations:
    
   
* Piece Movement and Mechanics
* Check Valid Moves
* Win Conditions
* Main Menu
* In Game Menus - Pause Menu with access to the Options menu from here
* Options Menu - Volume Settings & Rules of Checkers
* Stats Manager - keep track of amount of wins by each player

## Meetings With Designer
***
### 21st October 2020
I messaged the designer on Microsoft Team and asked her for the Design Document. Upon looking at the document, I realised that as this game was a Board game, it would be a bit more difficult than the other game categories because I would have to be able to implement turns for the two players, be able to recognize valid moves, tell the players when they **have** to make a certain move, i.e. when a player has the chance to jump over an opponent's piece they must take it.  
![Asking For Brief](https://github.com/dylancreaven/CheckersProject3D/blob/main/Images/askingForBrief.png)
### 29th November 2020
I met up with my designer, to show her what I had already created. At this point, I had a very basic main menu with just a play button on it and a game level that was completely bare but for the checkers board. But at this point, I had a working checkers game between two players on one machine/device, and the designer seemed very happy with what I had put together. She asked me to add in a few items around the checkers board to not make it seem so bare and empty.
![FeedBack From Designer](https://github.com/dylancreaven/CheckersProject3D/blob/main/Images/feedbackfromdesigner.png)

### 12th December 2020
I messaged the designer a few questions and concerns of mine, especially with me not be able to implement an AI opponent in time for the deadline, and if it was okay to not prioritize the AI enemy and simply polish up the other aspects of the game e.g. Stats page, Main Menu, animations etc. Which she said was okay by her, that the AI was not a top priority for this project and to focus on the other aspects, like listed above.
![Questions about Brief](https://github.com/dylancreaven/CheckersProject3D/blob/main/Images/qustionsaboutSpecs.png)
## Development 
### 1st November
To start development, I made a 3D game project in Unity. I started by importing in assets from [N3K EN](https://www.dropbox.com/s/s8h0kd0dhjqkv1q/checkers_art.rar?dl=0) on YouTube. This imported the Checker's board, pieces, and materials for each, including a material for when a piece is 'kinged'.
I followed N3K EN's tutorials on making a Checkers game for creating the game's rules and mechanics. To Start, I wrote the script to get the pieces to spawn on the board in the correct places (i.e. on the dark spaces on the board). I also made a very small. empty main menu scene with only a canvas with a button on it that brought the player to the game scene.
### 14th November
Next part of development was to get the pieces moving across the board after the player drags them. Then I had to put in game logic to see if the spot was a valid move i.e. 
* Was it a dark space
* Was it one space diagonally from the piece's current position
* Was the space empty<br/>
So the script is able to see the possible moves for each piece and can verify if a move is valid e.g. checks if there's a free space there, if the player is trying to jump over a piece, script has to make sure the piece is not the player's own colour i.e. a white piece can not jump over a white piece.
![In the middle of a Game](https://github.com/dylancreaven/CheckersProject3D/blob/main/Images/gameInSession.png)<br/>
### 21st November
Now that I had a good foundation of a level, I started to add more advanced rules/ game logic to the game. I added in the ability to 'hop' over an opposition's piece if the space diagonally behind it is empty. If the player hops over an enemy's piece then that piece is destroyed and the opposition has one less piece they can move around.
### 29th November 2020
With now being able to take away opponent's pieces, I managed to keep track of how many white/black pieces are still loaded, and constantly check that number to see if anyone wins (i.e. if amount of black pieces=0, then white wins and vice-versa). With this done, I had to implement a way for the player 'king' a piece should they reach the last row on their opponent's side. For this I used the assets and Tutorials from N3K EN's [video](https://www.youtube.com/watch?v=iR1rG8Fo6X0&list=PLLH3mUGkfFCVXrGLRxfhst7pffE9o2SQO&index=6) on making a king piece. He provides the assets for the king piece material and for the animation that the piece does once it is kinged (it does a small flip in the air). The script that recognizes if the piece should be kinged, looks at which row the piece is in (the rows are in an array 0 - 7, as there are 8 rows on a checkers board). If the piece is on row array index 7 and has not already been kinged, then it is kinged and the material on the piece changes, and the king animation plays.
Once a piece is kinged, the piece must be able to not only move forwards diagonally but also backwards, giving the player more versatility and freedom of movement and strategy against their opponent.
It was this version that I showed to my designer, and they seemed very happy with the results thus far, and told me to keep it up, but maybe add more items to the game scene and main menu.
![Kinged Piece](https://github.com/dylancreaven/CheckersProject3D/blob/main/Images/kingedPiece.png)<br/>
### 30th November 
Since I now have a working checkers level, with a player being able to play against a friend, and kill opposition pieces/ king their pieces, win the game after taking all of the opponent's pieces, I made a start on improving the basic, one button main menu I had. I added an animation to the play button which would make the button stretch out and then shrink back in when highlighted by the player's cursor. I added the board game in the background, behind the canvas, with a black piece and a white piece on it. i added a looping animation to the main Camera so that it would continuously spin slowly around the board.
### 3rd December 2020
I have tried to add an AI level to the game but I don't understand the theory behind the mini-max algorithm that well, and I have not found many helpful videos on using that algorithm in unity/c# specifically. I will have to consult my designer to see if the AI level is a priority, or can I focus on the other aspects of the game such as game menus, settings, stats tracking etc. In the meantime, I added multiple assets to the game scene. I added:
* [A bed, which comes with the assets for the bedroom walls, and a 6-sided coastline skybox ](https://assetstore.unity.com/packages/3d/props/interior/realistic-bed-01-107993)
* [A wooden Floor](https://assetstore.unity.com/packages/3d/props/interior/dining-set-37029)
* [A trashcan](https://assetstore.unity.com/packages/3d/props/furniture/trash-bin-96670)
* [Office Plants](https://assetstore.unity.com/packages/3d/props/interior/paintings-free-44185) 
* [Paintings](https://assetstore.unity.com/packages/3d/props/interior/paintings-free-44185)
* [A table for the Checker's board to go on](https://assetstore.unity.com/packages/3d/props/furniture/table-162871) 
* [An Office Chair](https://assetstore.unity.com/packages/3d/props/furniture/office-room-furniture-70884)
* [A flower in vase on the table](https://assetstore.unity.com/packages/3d/props/interior/dining-set-37029)
* [A lamp on the desk](https://assetstore.unity.com/packages/3d/props/electronics/old-ussr-lamp-110400)
* [A laptop](https://assetstore.unity.com/packages/3d/props/electronics/hq-laptop-computer-42030)
* [A notepad with pens & pencils](https://assetstore.unity.com/packages/3d/school-supplies-96667)<br/>
All this to add to the atmosphere of the game, to give the game a homely and cosy aesthetic .
![Game Scene](https://github.com/dylancreaven/CheckersProject3D/blob/main/Images/gameBedroom.png)<br/>

### 7th December 2020
I added a settings icon on the main menu that takes the user to the settings scene. Here, the scene is split by two tabs; Settings & Rules. If the player clicks on the rules tab, then the screen changes to show the rules of checkers, and if they click on the Settings tab, they can see the available settings for the player. For the settings I added a music source to the main menu to play music (I chose the [UNO 2k17 Soundtrack](https://www.youtube.com/watch?v=-chYekeAA7o) to play). This music i chose a mixer as the output method. Then, inside the Settings page, I added a slider and a script to that slider that would control the volume of the music's mixer output. I made the audio source a Singleton as well, so that it was not destroyed when loading a screen, and it did not duplicate itself when ever the main menu was loaded. 
![Settings&Rules](https://github.com/dylancreaven/CheckersProject3D/blob/main/Images/settingsRules.png)<br/>
Then after that, I added a pause menu canvas to the game scene that only ever visible when the player pressed the Esc key. When the pause menu was up, the game's time Scale was set to 0, to freeze time. This canvas had buttons to either resume the game, to bring up the settings page, or to quit to the main menu. When the player resumed the game again, the time scale was set back to 1 and everything would resume as normal. 
![Pause Menu in-game](https://github.com/dylancreaven/CheckersProject3D/blob/main/Images/pauseMenu.png)<br/>
I added a stats page to the main menu, which was very similar to the Settings page in that it had only a canvas on it, except this scene only had one tab; the Stats. The Stats show how many wins the White team has had, and how many wins the black team has. I made a player preferences integer variable to keep track of the wins, so that even when the player stops running the game, the stats are  saved. In my CheckerBoard script where I have the methods to declare if someone has won (i.e. all the pieces are gone), i simply add to the wins count integer and and set that as the new player preferences integer. Then inside the Stats Script, I set the UI Text object as the player preferences integer, but I converted that integer to a string so that the Text object was able to properly restore it.
Finally, for the stats page, I added a reset button that would set the player preferences integers for both the white wins and the black wins to 0 and then refresh the page.
![Stats Tracker](https://github.com/dylancreaven/CheckersProject3D/blob/main/Images/stats.png)
***

### Conclusion
Now that the Game is complete the Designer and I are very pleased with the final product. I believe I met most of the design requirements outlined, in the design document, although I would have liked to have been able to implement an AI opposition before the deadline but I was unable to due to time constraints  I made some small changes to the game UI design and usability, especially with having the settings and rules on one scene, albeit in two tabs, rather than two separate scenes, which I believe made the user experience as a whole more friendly and intuitive. Grace was very open to changes within the project, and she gave me a lot of creative freedom in terms of the level/ menu layouts and was very enjoyable to work with. Overall, I had a lot of fun making the project and I think the game itself was a success.

***
END


