Welcome to the colorMatch wiki!

# ColorMatch Proposal
### MVP Features
* Player character that can move laterally and switch colors
* Falling shapes of different colors generated randomly that the user can catch
* A life system
* A scoring system
* Sounds for different actions (when user catches a color, misses a color, etc.)
* A how to play page
* Options to mute or pause the game

### Technologies
* JavaScript
* HTML/CSS
* Canvas
* Webpack 

### Wireframe
![Imgur](https://i.imgur.com/MpEHlGZ.png)

### Work Accomplished Over the Weekend
* Completed MDN 2D breakout game to learn Canvas
* Planned out the general rules of the game
* Started coding out skeleton
    * Set up webpack
    * Set up player and game classes
* Doing research on:
    * How to implement sounds in a game
    * How to addEventListener when using different JavaScript files
* Coded ability for player square to move laterally
* Added restraints to player square movements so that it cannot move out of the page
* Added ability for player square to change colors by pressing A, S, D, or F

### Timeline
* Monday
    * Get player controls working (move left/right and switch colors with A,S,D,F)
    * Finish random falling shapes
        * No more than 1 block per row
        * Random colors each spawn
* Tuesday
    * Game logic/scoring system
* Wednesday
    * Get audio working
    * Mute functionality
* Thursday
    * Styling
    * "How to Play" page
    * Pause game
* Friday
    * Styling
### Bonus features
* Users can select different difficulties
    * Could have more colors to switch through, shapes could fall faster, fewer lives, etc.
* Implement sprites 
    * Instead of matching colors, can have sprites for different animals and their corresponding favorite foods