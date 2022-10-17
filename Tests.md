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



## Automatic tests

UC1

Functional requirements 2.
"A die is used."

Make automatic tests to test the die.

UC2

Test that the battles between characters and monsters are calculated correctly.
