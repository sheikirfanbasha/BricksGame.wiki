Welcome to the BricksGame wiki!

# Table of contents

[1 Introduction]()

[2 Prerequisites]()

[3 Decision on Technology Stack]()

[4 Mock Design of The Game]()

[5 Development]()

[5.1 Setting up the Stage]()

[5.1.1 Phase1 : Creation of Static Elements]()

[5.1.2 Phase2 : Creation of Dynamic Elements]()

[ 5.1.3 Phase3 : Creation of HUD Elements]()

[5.2 Setting up the Game Mechanics]()

[6 Conclusion]()

[7 References]()

## 1. Introduction
![introduction](https://user-images.githubusercontent.com/8801972/28761118-04a480d0-75ca-11e7-8f3f-5c4aece344ea.png)

- Classic game
- Bricks at top of screen
- "Pad" at bottom of screen to bounce a ball between brick and pad.
- When ball hits a brick, the brick is destroyed.

## Prerequisites

- Beginner knowledge of HTML, CSS. Dive in [Codecademy](www.codecademy.com/en/tracks/web)
- Intermediate knowledge of Javascript.
- Browser supporting developer tools. Recommended [Google Chrome](https://www.google.com/chrome/browser/desktop/)
- Text Editor. Recommended [Sublime Text](http://www.sublimetext.com/2)

## Decisions on Technology Stack

Available options for developing bricks game are :

- [Canvas](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
- [SVG](www.w3schools.com/svg/)
- Open source javascript game engines like [EaselJS](http://createjs.com/EaselJS), [PlayCanvas](https://playcanvas.com/), [Three.js](https://threejs.org/) etc.,

Since Bricks Game has only 2D elements with physics interaction in it. We narrowed down to use either Canvas or SVG.

The following are the facts we discovered:

- Canvas doesn't handle to refresh/repaint the screen automatically. Moreover, all the states of elements drawn on the Canvas should be kept in track in order to repaint.
- On the other hand, SVG handles the refreshing part and updates/repaints the screen automatically if the elements/element-properties are changed.

Thus, we opted SVG as a current development stack. And decided to simulate the physics interaction through code.

Note : Since Bricks Game has less graphical elements it is ok to use SVG. If the graphic elements are more then Canvas will definitely take over on SVG. So, select this stack as per your game. 

