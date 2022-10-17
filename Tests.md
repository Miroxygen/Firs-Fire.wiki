# Manual tests

## UC1 - Requirement 1b. 

**"The player will chose how many characters to be inside the game. The characters are randomized"**

### Specification

**Mainscenario**
1. The selected number of characters are generated.

**Alternative scenarious**

None.

Testcase 1.0

Input.

*. Click on the button "New Game".
*. In the select box, next to the text "How many characters do you want in the game?", select 3.
*. Click on the button "Start game".

Output.

* A big grey screen should appear when clicking on New Game.
* To the left is a long box with instructions on how to play.
* In the screen the text "How many characters do you want in the game?" exists, as well
 as a select box with the number 1-4, and a big button with the text "Start game."

![Screenshot 2022-10-17 at 07-37-49 Document](https://user-images.githubusercontent.com/89847326/196097389-f25b6fd4-ad79-4bd4-ba34-f2feb83fd93a.png)

* When the game has started these things should be replaced by, on the right, a text on the top called
 "Monster". 
* In the middle a blue square which contains what looks like a little figurine. Below the
blue square is a button with the text "Randomize map". 
* To the left, in the top, is a text "Characters".
* Below is a column with three grey balls.

![Skärmbild 2022-10-17 073852](https://user-images.githubusercontent.com/89847326/196097482-02057951-3d75-4c43-ab45-71c26a2104cc.png)


## UC2 - Requirement 1c. 

**"A map is randomized."**

Prerequisites : 

Have done UC1.

### Specification 

**Mainscenario**

1. A map is randomized.

**Alternative scenarious**

None.

Testcase 1.0

Input.

* Click on the button "Randomize map."

Outut.

* In the the blue box, different green, grey and red/orange spots should have appeared.
* Below it a new button with text "I want this map!".

![Skärmbild 2022-10-17 074623](https://user-images.githubusercontent.com/89847326/196098536-3014c0c9-192a-4118-8759-fece68a04cc8.png)

## UC3 Requirement 1d.

Prerequisite.

Have done UC1.

**"Monstersspawns are randomized."**

**Mainscenario**

1. Four new monsters are randomized.

**No monsters are randomized.**

Testcase 1.0

Input.

* Inspect the pages HTML.
* Find a div named "monsterHolder" and a div named "bossHolder" (check the picture for parentage).


Output.

* monsterHolder should contain three random-monster-card children.
* bossHolder should contain one random-monster-card child.

![Skärmbild 2022-10-17 075632](https://user-images.githubusercontent.com/89847326/196100003-ae3fa2c1-f156-424d-8a20-8f5f7ba700e4.png)

## UC4 Requirement 4b.

**Prerequisite**

Having done UC3.

**"At the start of each game one of the randomized monsters are selected as the boss"**

**Mainscenario**

1. One of the monsters are selected as boss.

**Alternative scenario**

None.

Testcase 1.0

Input.
* From UC3, check that the bossHolder really holds a random-monster-card child.

Output.

* bossHolder contains a random-monster child.

## UC5 Requirement 2.

**A die is used to walk troughout the map**

**Prerequisite.**

UC1 and UC2.

**Mainscenario**

1. Player rolls die.
2. Piece walks according to the die value.

**Alternative scenario**

None.

Testcase 1.0

Input.

* Click on the button "I want this map!"
* Click on "Roll die."
* Look at the new position for the piece on the map.

## UC6 Requirement 2b. 

**"In the game random monsters should spawn. The player will fight it with the characters."**

**Prerequisite**

UC5.

**Mainscenario**

1. A random monster event occurs and a monster appears.

**Alternative scenario**

None.

Testcase 1.0

Input.

* Roll the die untiil you get the monsterevent.

Output.

* The battlescreen appears. 
* It contains a white box with the text "BATTLE!" and a blue button with the text "Charcter turn".
* On the right side a monster has spawned.
* On the left, the characters sheet is automatically "clicked" up.
* On top of the monster and character are two respective healthbars.

![Skärmbild 2022-10-17 081015](https://user-images.githubusercontent.com/89847326/196101656-811f8a68-97f6-4a58-8e7d-09fbc9785d73.png)

## UC7 Requirement 5.

**"The players characters will fight the monsters."**

**Prerequisite**

UC6.

**Mainscenario**

1. The player will strike the monster.
2. The monster will strike the player.
3. One of them will eventually die.

**Alternative scenario**

None.

Input.

* Press the button "Character strike".
* Press the button "Monster strike"
* Repeat 1 and two until either the monster or characters health is 0.

Output.

* A new text will appear below the strike button telling the outcome of the strike.
If its a damaging strike the healthbar should show the visual difference. If its a dodge 
nothing will happen to the healthbar.

![Skärmbild 2022-10-17 082223](https://user-images.githubusercontent.com/89847326/196103859-0c6a7b9b-9005-4e6d-89e5-68bd8afad2e5.png)

* Eithers health will reach 0, displaying 0 below the healthbar and changing the text accordingly.

![Skärmbild 2022-10-17 082414](https://user-images.githubusercontent.com/89847326/196103893-9be9b1a2-954a-46d5-9847-3fa891fea32e.png)

## UC8 Requirement 5a.

**"Player always strikes first in the fight."**

**Prerequisite**

UC6.

**Mainscenario**

1. The strike button reads "Character strike."

**Alternative scenario**

None.

Input.

* Do UC6.
* Check the text on the strikebutton.

Output.

* Strike button reads "Character strike".

## UC9 Requirement 5b. 

**"Stats are used to determine outcome."**

**Prerequisite**

UC6.

**Mainscenario**

1. Character and monster constistuion should determine health, and be 10 times greater.

**Alternative scenario**

None.

Testcase 1.0

Input.

* Do UC6.
* Check character and monster constisuion and their healthbar numbers.

Output.

* The constisuion should be 10 times greater than the healthbar number.


## UC9 Requirement 5c. 

**"When a characters or monsters health has reached 0, they die."**

**Prerequisite**

UC6.

**Mainscenario**

1. When a healthbar number reaches zero, corresponding entity will die.

**Alternative scenario**

None.

Testcase 1.0

Input.

* Do UC6 until mainscenario point 3 happens.
* Check that the one with 0 health has died.

Output.

* One of the healthbar numbers are 0.
* The text will display either, "You diead! Better luck next time." or "Monster has died! You won this time."
depending on who diead.

## UC10 Requirement 5d.

**"If all characters die, the game is over."**

**Prerequisite**

UC6.

**Main scenario**

1. When all characters are dead, the game is over.

**Alternative scenario**

UC10. (If you don't die)

Testcase 1.0.

Input. 

* Fight the monsters until you have no living character left
when your current character dies.
* Click the button "End battle".

Output.

* When one character dies the next one in line becomes available for fight and is pushed up.
The monsters health is the same.

![Skärmbild 2022-10-17 084601](https://user-images.githubusercontent.com/89847326/196107960-b60aa947-d625-4f28-984d-72f0f61a3437.png)

First character dies.

![Skärmbild 2022-10-17 084805](https://user-images.githubusercontent.com/89847326/196107995-0b0faf37-241d-46c6-8381-d5b5ce753ace.png)

Second character dies.

* When the last character is dead, and the "End battle" button is pressed, the game window disapperears and a new 
window appears. It has a red background and a white text reading "Winning isn't everything".


![Skärmbild 2022-10-17 084838](https://user-images.githubusercontent.com/89847326/196108423-dc582f43-aa12-4249-b4a3-c989e897b163.png)
Last character dies.

![Skärmbild 2022-10-17 084855](https://user-images.githubusercontent.com/89847326/196108285-d4b2c22d-331d-43e0-a566-ca3387496b2e.png)
End screen.


## UC11 Requirement 4.

**Prerequisite**

UC6.

**"Win the game by finding the boss and kill it."**

**Mainscenario**
1. Win all the regular monster fights.
2. Get the monster event.
3. The boss will appear.
4. Kill it.

**Alternative scenario**

UC10. (If all your characters die)

Testcase 1.0

Input.

* Start the game with four players, this will make it easier to win.
* Do the events until you've killed all three regular monsters.
* Get the monster event again, this time the boss will appear.
* Kill the boss.
* Press the "End battle" button.

Output.

* Do UC1 (but with four players) , 2, 3 and 4.
* All three regular monsters are defeated.
* When the boss arrives, the battle windows text is different,
and the event text too.

![Skärmbild 2022-10-17 085831](https://user-images.githubusercontent.com/89847326/196109716-2a47981c-f809-4bde-a9ae-af22a3bd6e8b.png)
Bossbattle text.

* When the button is pressed, the game window is removed.
* A new end screen appears. 
* It has a green background and black text that says "Congratulations! You won the game.".


![Skärmbild 2022-10-17 090019](https://user-images.githubusercontent.com/89847326/196109964-6678c4af-91da-4b8d-bc24-67b57c8abb2c.png)
End screen.


## Automatic tests

### Check all tests code in the test-feature branch.

**Testing BattleCalculator**

![Skärmbild 2022-10-17 090241](https://user-images.githubusercontent.com/89847326/196110276-8b58cf0b-b7d1-41c8-9155-a6dd23b7bad3.png)


**Testing WillChanceOccurCalculator**

![Skärmbild 2022-10-17 090320](https://user-images.githubusercontent.com/89847326/196110372-d3c6ad0b-be24-43ea-81a4-d3f4a13a5e27.png)


**Testing Die**

![Skärmbild 2022-10-17 090353](https://user-images.githubusercontent.com/89847326/196110470-c9d9ccfb-afe4-40af-a5b9-863354047c36.png)


**Testing ResistanceCalculator**

![Skärmbild 2022-10-17 090439](https://user-images.githubusercontent.com/89847326/196110590-e2d80cff-1701-4696-882b-09d0e52c9680.png)

