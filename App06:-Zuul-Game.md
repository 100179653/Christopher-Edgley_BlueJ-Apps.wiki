# App06: Zuul Game Console Application
## Collaboration task: Phill Horrocks & Chris Edgley
*[Start by creating a GitHub repository by Using This BlueJ Template](https://github.com/BNU-CO452/App06-Zuul)*    
*[Start by creating a GitHub repository by Using This IntelliJ Ultimate IDEA Template](https://github.com/BNU-CO452/IJ-App06-Zuul2)*
## Description (10 Marks)

 You awake, groggily, your vision blurred, eyes rolling around. The piercing wailing of the ship’s alarm system is bringing you round faster than your concussion would like. “WARNING: HULL BREACH. WARNING: HULL BREACH. LIFE SUPPORT SYSTEMS CRITICAL. APPROXIMATE TIME TO OXYGEN DEPLETION 3 MINUTES”. Your eyes make out the flashing of the alarm lights and the warning messages flashing on the ship’s main console. There is a clock on the console, counting down the minutes. You pick yourself up and manage to stagger to the ship’s console and turn off the cacophonous noise of the alarm. Slowly, eye’s still going in and out of focus, you bring up the ship’s schematic and damage report on the computer. The damage report states that the ship's quarters have sustained critical damage and no life forms are being reported. Your crew is gone. Just then, your suit reports a critical oxygen leak - your oxygen tank has taken damage and is losing pressure fast. The suit damage report states you have less than 2 minutes of oxygen remaining. You realise you don’t have enough oxygen to make it to the escape pod in time, unless of course you can find replacement oxygen… Your objective is to locate oxygen and explore the failing ship to find objects to aid your escape. Good luck.

## Code Link
[Link to App06 Repo](https://github.com/eighteentee/app06)

This game is based on the classic console based game  *Colossal Cave Adventure* by Will Crowther (1975) see
* [Colossal Cave Adventure Play Through](https://www.youtube.com/watch?v=O3etkSoHrR8&ab_channel=GladeSwope)   
* [Colossal Cave Adventure Short Play](https://www.youtube.com/watch?v=sfGrPM5Bxeo&ab_channel=FridayNightArcade)   
* [Colossal Cave Adventure Clone GitHub Repo](https://www.youtube.com/watch?v=UFu1WGJP6rQ&ab_channel=RedHatDeveloper)  
* [GitHub Repository](https://github.com/tvall43/open-adventure)   
* [Play the Game](https://www.amc.com/shows/halt-and-catch-fire/exclusives/colossal-cave-adventure)
## User Requirements
You have been tasked with creating a new small version of Zuul to use as proof of concept.  
For this purpose you game should contain a minimum of 8 rooms for individual programmers,  12 rooms for a team of two and 16 rooms for a team of 3.  
The game prototype must include the following new features:-
1. Add a Player object with energy and a score.
2. A set of Items that the player can pick up and use (minimum of 3 individually, 5 teams of 2, 7 teams of 3)
3. A Map object that contains a set of interconnected rooms
4. An increased set of recognised command words (minimum of 4 individually, 6 teams of 2, 8 teams of 3)
5. A clear single objective.
## The Game Map
![Game map](https://github.com/eighteentee/phill_horrocks-bluej-apps/blob/master/wiki_images/App06/game_map.png)
## Example of Game Requirements
Out game will consist of 12 rooms based on the classic C-lossal Cave Adventure and the objective is to find the hidden treasure which is in a room that is difficult to find.  Some of the rooms have items that must be used in order to progress.
[Text for room descriptions](https://github.com/eighteentee/phill_horrocks-bluej-apps/blob/master/wiki_images/App06/room_descriptions_app06.txt)
### Item List
1. Tennis racquet
2. Ball can't be picked up without having a tennis racquet.

## Software Design
### UML Use Case Diagram (20 Marks for 10 use cases)
*The student should add a use case diagram summarising the functionality of the game* 
![Use Case Diagram](https://github.com/eighteentee/phill_horrocks-bluej-apps/blob/master/wiki_images/App06/App06_use_case.jpg)  
### UML Class Diagram (20 marks for 10 classes)
*The student should replace this class diagram with a class diagram of their completed game* 
The design must be an extension of this basic design.   
![Basic Design](https://github.com/eighteentee/phill_horrocks-bluej-apps/blob/master/wiki_images/App06/App06_uml.jpg)
*The student should include a more detailed Class Diagram *
## Black Box Testing (40 marks for 20 Black Box Tests)
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*

[Black Box Test](https://github.com/eighteentee/phill_horrocks-bluej-apps/blob/master/wiki_images/App06/app06_black_box.pdf)

  
## Game Walkthroughs (Testing 40% of total)
*To test the game each member of the team must produce one example walkthrough of playing the game such as the one shown below.
These walkthroughs should include*
1. Going into each of the rooms
2. Winning the game
3. Losing the game
4. Picking up each item
5. Using each item
6. Using each command word
7. Updating the player status and score
[App06 Tests 1-10](https://github.com/eighteentee/phill_horrocks-bluej-apps/blob/master/wiki_images/App06/App06%20Tests%201-10.txt)
[App06 Tests 11-20](https://github.com/eighteentee/phill_horrocks-bluej-apps/blob/master/wiki_images/App06/App06%20Tests%2011-20.txt)

## Programming Issues (20 marks for 10 issues)
*Each member of the team must have posted at least 3 issues and a total of 10 issues*
1. BlueJ was difficult to work with due to crashing and slow IDE.
2. Testing could become laborious due to the number of rooms and interactivity needed.
3. The output of the terminal could have utilised colour, sadly BlueJ does now allow this.
4. At various points, it would have been nice to have a 'press any key to continue' - this is impossible with the BlueJ terminal.
5. Collaboration was awkward as the IDE would often write changes to the Git structure with no reason making managing the repo difficult.
6. Writing room descriptions to fit into the terminal window was especially taxing.

## Application Evaluation (10 Marks for 5 improvements)
*An evaluation with list of at least 5 ways the game can be improved or extended.*
1. The game could be networked with a number of other live players in real time.
2. As point 1, this could be made to add collaboration on tasks.
3. The number of interactive elements could be increased.
4. Single commands for direction could be implemented to improve input efficiency.
5. The mechanism for utilising keys to unlock doors could be improved.
6. There could be a method which simply marks a particular door or area with a boolean, either locked or unlocked.
7. There could be other characters introduced who can offer items in return for other items.
8. Introduction of a teleportation system to take players to a random room in the game map.
9. Directions could be expanded to include NE, NW, SE and SW plus crawl, stand etc.
10. Poisoned food could be introduced to harm the player.
11. In our game, the player's oxygen is the driver to get to the end, a timer could also be introduced to ramp up the tension.
12. The addition of graphics.
13. The addition of a GUI with 'point and click' to make navigation quicker.
14. String commands together to form an English-like structure.
15. The player could be chased by an antagonist, and if caught, the game would end.