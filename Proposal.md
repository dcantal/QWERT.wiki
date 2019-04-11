# QWERT
## Background and Overview
QWERT is a musical rhythm game where the player receives points for hitting the correct note at the correct time. 

## MVPs
Players will be able to:

 - [ ] Receive points for pressing keys on the keyboard at the correct time
 - [ ] Hear the song for the corresponding note track
 - [ ] See feedback if they are playing correctly
 - [ ] Mute the game


The project will also include:
 - [ ] Instructions on gameplay (Modal)
 - [ ] A production README

## Wireframes
The app will consist of a single screen with game screen showing a note track, gameplay controls, a mute button, and nav links to the Github and my LinkedIn. 

![wireframe](https://s3.amazonaws.com/gathr-dc-seeds/qwert-wireframe.png)

## Architecture & Technologies
This app will be implemented using the following technologies:
  * Vanilla JavaScript - structure and game logic
  * CANVAS - DOM manipulation and rendering
  * AWS S3 for hosting a song
  * Webpack for bundling scripts

## Implementation Timeline
#### Day 1:
 - [ ] Setup `webpack`, index.html, and entry.js file
 - [ ] Setup Canvas to show note track and notes
 - [ ] Receive timing of user input
 - [ ] Compare timing of user input to game timing

#### Day 2
 - [ ] Create note track in code
 - [ ] Render note track with Canvas
 - [ ] Add music to game

#### Day 3:
 - [ ] Build out the score
 - [ ] Build out game mechanics such as failing, combos, restarting

#### Day 4:
 - [ ] Finish styling of surrounding components

## Bonus Features
 - [ ] Multiple difficulties
 - [ ] Additional songs
 - [ ] "Strumming" mechanic to allow for rapid note registering