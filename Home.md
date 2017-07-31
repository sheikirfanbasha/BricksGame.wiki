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

**Note** : Since Bricks Game has less graphical elements it is ok to use SVG. If the graphic elements are more then Canvas will definitely take over on SVG. So, select this stack as per your game. 

## Mock designs of the Game

![bricksgame-designcollage](https://user-images.githubusercontent.com/8801972/28761553-002dbd0c-75cd-11e7-850f-7bd94ecdade3.png)

## Development

We will describe the development phase in stages. Each stage will end up with a small prototype of a fully functional game. Once all the stages are completed, you will be having fully functional Game.

### Setting up the Stage

The first and foremost thing is to set up the stage for our Game. The key element to be considered in this stage is, identification of static, dynamic, HUD(Heads Up Display) and Special Effects elements in our game. After a fruitful discussion, we categorized our elements as follows :

- Static Elements
  - Left Wall
  - Top Wall
  - Right Wall
- Dynamic Elements
  - Bricks(could be destroyed)
  - Paddle(could be moved)
  - Ball(should be bouncing)
- HUD Elements
  - Score
  - Number of chances
  - Time
- Special Effects
  - Stars
  - Making the bricks fall
  - Sound effects


#### Phase1 : Creation of Static Elements

Steps:

- Creation of svg element
- Creation of outer box to contain our walls
- Creation of three walls

Output: 

![01_bricksgamebg](https://user-images.githubusercontent.com/8801972/28761622-7f6eb26a-75cd-11e7-9ee0-2dad6eedfa34.png)

The HTML Code:

```html
<!DOCTYPE html>
<html>
   <meta charset="utf-8">
   <title>Bricks Game</title>
   <head>
      <style>
         .wall {
         stroke: #000000;
         fill  : #D94A5C;
         stroke-width : 2;
         }
      </style>
   </head>
   <body>
   	<!-- Lets define svg element with width 1000 and height 600 -->
      <svg xmlns="http://www.w3.org/2000/svg"  height="600" width="1000">
      	<!-- Lets draw the outer box which contains our walls -->
         <rect x="10" y="10" width="820" height="580" style = "fill : none; stroke : #000000;storke-width : 2"/>
         <rect id = "topWall" class = "wall" x="20" y="20" width="800" height="50"/>
         <rect id = "leftWall" class = "wall" x="30" y="71" width="50" height="520"/>
         <rect id = "rightWall" class = "wall" x="760" y="71" width="50" height="520"/>
      </svg>
   </body>
</html>
```

#### Phase2 : Creation of Dynamic Elements

Steps:

- Creation of paddle
- Creation of bricks
- Creation of ball

**Note** : The order of creation of elements is very important because it is in the same order our browser renders them. Since ball has to be seen on the top, we will be creating ball and adding it to SVG at the last.

Output: 

![02_bricksgamehomescreen](https://user-images.githubusercontent.com/8801972/28761654-d8369b4c-75cd-11e7-90dd-7ca30c9598a2.png)

##### Creation of paddle

```html
<!-- Lets create paddle which sits at position ( 360, 520) and having width 130 and height 30 -->
      <rect id = "paddle" class = "wall" x="360" y="520" width="130" height="30"/>
```

##### Creation of bricks:

Since bricks are arranged in a grid fashion we can create and add them to svg element through java script. The code snippet is as follows : 

```javascript
var svgEl = document.body.querySelector('svg');
var horizontalSpacing = 10;
var verticalSpacing = 10;
var initialX = 95;
var initialY = 80;
var width = 100;
var height = 30;
var gridSize = 6;
 
for(var i = 0; i < gridSize; i++){
	var currentY = initialY + (height + verticalSpacing) * i;
	for(var j = 0; j < gridSize; j++){
		var currentX = initialX + (width + horizontalSpacing) * j;
		var b = createBrick(currentX, currentY, width, height);
		svgEl.appendChild(b);
	}
}
 
function createBrick(x, y, width, height){
	var b = document.createElementNS("http://www.w3.org/2000/svg", 'rect');
	b.setAttribute('x', x);
	b.setAttribute('y', y);
	b.setAttribute('width', width);
	b.setAttribute('height', height);
	b.setAttribute('class','brick');
	b.setAttribute('rx', 20);
	b.setAttribute('ry', 20);
	return b;			
}
```

##### Creation of ball:

Since ball has to be rendered on the top of all the elements. We must add ball to svg element at the last. Hence, we are creating and adding ball through javascript. The code snippet is as follows: 

```javascript
var ballEl = createBall();
svgEl.appendChild(ballEl);
 
 
function createBall(){
	var ballEl = document.createElementNS("http://www.w3.org/2000/svg", 'circle');
	ballEl.setAttribute('id','ball');
	ballEl.setAttribute('cx','425');
	ballEl.setAttribute('cy','500');
	ballEl.setAttribute('r','15');
	ballEl.setAttribute('fill','#D94A5C');
	return ballEl;
}
```

#### Phase3 : Creation of HUD Elements

Steps:

- Creation of Title 'Bricks'
- Creation of number of chances (on to top left corner)
- Creation of Timer (on to the top right corner)
- Creation of Score (on to the bottom left)

Output:

![03_bricksgamehomescreen_hud](https://user-images.githubusercontent.com/8801972/28761725-55c1ad68-75ce-11e7-88f7-003feae577fc.png)

The code snippet is as follows : 

```html
<text x="360" y="55" fill="black" style = "font-size:32px;stroke : #000000">Bricks</text>

<!-- Lets create the HUD for chances -->
<rect x="50" y="35" width="60" height="20" style = "fill : none; stroke : #000000;storke-width : 2"/>
<text id = "life" x="120" y="55" fill="white" style = "font-size:28px;stroke : #FFFFFF"> * 3</text>

<text id = "time" x="650" y="55" fill="white" style = "font-size:28px;stroke : #FFFFFF">Time : 0 sec</text>

<text id = "score" x="100" y="580" fill="black" style = "font-size:28px;stroke : #000000">Score : 0</text>
```
#Note :# Special Effects are part of Game Mechanics. So, we will handle that in next section. 

#### Setting up the Game Mechanics

Having our stage ready, now its time to add life to our Game. To do so, we require few global variables and sort of custom data types which help us in keeping track of different states of each element in the Game. The following code snippet shows all such variables and datatypes used in the Game:

##### Data Modal 

```javascript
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

**Note** : Since Bricks Game has less graphical elements it is ok to use SVG. If the graphic elements are more then Canvas will definitely take over on SVG. So, select this stack as per your game. 

## Mock designs of the Game

![bricksgame-designcollage](https://user-images.githubusercontent.com/8801972/28761553-002dbd0c-75cd-11e7-850f-7bd94ecdade3.png)

## Development

We will describe the development phase in stages. Each stage will end up with a small prototype of a fully functional game. Once all the stages are completed, you will be having fully functional Game.

### Setting up the Stage

The first and foremost thing is to set up the stage for our Game. The key element to be considered in this stage is, identification of static, dynamic, HUD(Heads Up Display) and Special Effects elements in our game. After a fruitful discussion, we categorized our elements as follows :

- Static Elements
  - Left Wall
  - Top Wall
  - Right Wall
- Dynamic Elements
  - Bricks(could be destroyed)
  - Paddle(could be moved)
  - Ball(should be bouncing)
- HUD Elements
  - Score
  - Number of chances
  - Time
- Special Effects
  - Stars
  - Making the bricks fall
  - Sound effects


#### Phase1 : Creation of Static Elements

Steps:

- Creation of svg element
- Creation of outer box to contain our walls
- Creation of three walls

Output: 

![01_bricksgamebg](https://user-images.githubusercontent.com/8801972/28761622-7f6eb26a-75cd-11e7-9ee0-2dad6eedfa34.png)

The HTML Code:

```html
<!DOCTYPE html>
<html>
   <meta charset="utf-8">
   <title>Bricks Game</title>
   <head>
      <style>
         .wall {
         stroke: #000000;
         fill  : #D94A5C;
         stroke-width : 2;
         }
      </style>
   </head>
   <body>
   	<!-- Lets define svg element with width 1000 and height 600 -->
      <svg xmlns="http://www.w3.org/2000/svg"  height="600" width="1000">
      	<!-- Lets draw the outer box which contains our walls -->
         <rect x="10" y="10" width="820" height="580" style = "fill : none; stroke : #000000;storke-width : 2"/>
         <rect id = "topWall" class = "wall" x="20" y="20" width="800" height="50"/>
         <rect id = "leftWall" class = "wall" x="30" y="71" width="50" height="520"/>
         <rect id = "rightWall" class = "wall" x="760" y="71" width="50" height="520"/>
      </svg>
   </body>
</html>
```

#### Phase2 : Creation of Dynamic Elements

Steps:

- Creation of paddle
- Creation of bricks
- Creation of ball

**Note** : The order of creation of elements is very important because it is in the same order our browser renders them. Since ball has to be seen on the top, we will be creating ball and adding it to SVG at the last.

Output: 

![02_bricksgamehomescreen](https://user-images.githubusercontent.com/8801972/28761654-d8369b4c-75cd-11e7-90dd-7ca30c9598a2.png)

##### Creation of paddle

```html
<!-- Lets create paddle which sits at position ( 360, 520) and having width 130 and height 30 -->
      <rect id = "paddle" class = "wall" x="360" y="520" width="130" height="30"/>
```

##### Creation of bricks:

Since bricks are arranged in a grid fashion we can create and add them to svg element through java script. The code snippet is as follows : 

```javascript
var svgEl = document.body.querySelector('svg');
var horizontalSpacing = 10;
var verticalSpacing = 10;
var initialX = 95;
var initialY = 80;
var width = 100;
var height = 30;
var gridSize = 6;
 
for(var i = 0; i < gridSize; i++){
	var currentY = initialY + (height + verticalSpacing) * i;
	for(var j = 0; j < gridSize; j++){
		var currentX = initialX + (width + horizontalSpacing) * j;
		var b = createBrick(currentX, currentY, width, height);
		svgEl.appendChild(b);
	}
}
 
function createBrick(x, y, width, height){
	var b = document.createElementNS("http://www.w3.org/2000/svg", 'rect');
	b.setAttribute('x', x);
	b.setAttribute('y', y);
	b.setAttribute('width', width);
	b.setAttribute('height', height);
	b.setAttribute('class','brick');
	b.setAttribute('rx', 20);
	b.setAttribute('ry', 20);
	return b;			
}
```

##### Creation of ball:

Since ball has to be rendered on the top of all the elements. We must add ball to svg element at the last. Hence, we are creating and adding ball through javascript. The code snippet is as follows: 

```javascript
var ballEl = createBall();
svgEl.appendChild(ballEl);
 
 
function createBall(){
	var ballEl = document.createElementNS("http://www.w3.org/2000/svg", 'circle');
	ballEl.setAttribute('id','ball');
	ballEl.setAttribute('cx','425');
	ballEl.setAttribute('cy','500');
	ballEl.setAttribute('r','15');
	ballEl.setAttribute('fill','#D94A5C');
	return ballEl;
}
```

#### Phase3 : Creation of HUD Elements

Steps:

- Creation of Title 'Bricks'
- Creation of number of chances (on to top left corner)
- Creation of Timer (on to the top right corner)
- Creation of Score (on to the bottom left)

Output:

![03_bricksgamehomescreen_hud](https://user-images.githubusercontent.com/8801972/28761725-55c1ad68-75ce-11e7-88f7-003feae577fc.png)

The code snippet is as follows : 

```html
<text x="360" y="55" fill="black" style = "font-size:32px;stroke : #000000">Bricks</text>

<!-- Lets create the HUD for chances -->
<rect x="50" y="35" width="60" height="20" style = "fill : none; stroke : #000000;storke-width : 2"/>
<text id = "life" x="120" y="55" fill="white" style = "font-size:28px;stroke : #FFFFFF"> * 3</text>

<text id = "time" x="650" y="55" fill="white" style = "font-size:28px;stroke : #FFFFFF">Time : 0 sec</text>

<text id = "score" x="100" y="580" fill="black" style = "font-size:28px;stroke : #000000">Score : 0</text>
```
#Note :# Special Effects are part of Game Mechanics. So, we will handle that in next section. 

#### Setting up the Game Mechanics

Having our stage ready, now its time to add life to our Game. To do so, we require few global variables and sort of custom data types which help us in keeping track of different states of each element in the Game. The following code snippet shows all such variables and datatypes used in the Game:

##### Data Modal 

| Tables        | Are           |
| ------------- |:-------------:|
| ```/Base DataTypes
 
function Rect(x,y,width,height){
	this.position = {
		x : x || 0,
		y : y || 0
	};
	this.dimensions = {
		width : width || 0,
		height : height || 0
	};
}
 
function Vector2(x, y){
	this.x = x || 0;
	this.y = y || 0;
}
 
function Circle(cx, cy,r){
	this.position = new Vector2(cx,cy);
	this.radius = r || 0;
}
 
 
//Derived DataTypes
 
//ball extends circle and have additional propery named velocity
function Ball(){
	this.velocity = new Vector2();
}
Ball.prototype = new Circle();
 
//Star Contains position and display attribute
function Star(){
	this.position = new Vector2();
	this.display = "none";
}
 
 
function Brick(){
	Rect.apply(this, arguments);
	this.type = "normal";
	this.isDead = false;
	this.destroy = function(){
		this.isDead = true;
		//callback();
	}
}
Brick.prototype = new Rect();```      | ```right-aligned``` |
```

```javascript
function AudioManager(){
	this.playClip =  function(clip,volume){
		clip.volume = volume || 0.6;
		if(!clip.paused){
			clip.pause();
			clip.currentTime = 0;
		}
		clip.play();
	}
}
 
function GameState(score, life, time, paddle, ball){
		this.score = score;
		this.life = life,
		this.time = time,
		this.ballPosition = {
				x : ball.position.x,
				y : ball.position.y
		};
		this.paddlePosition = {
				x : paddle.position.x,
				y : paddle.position.y
		};
}
 
function Game(){
	this.initialState;
	this.paused = false;
}
 
Game.prototype.pause = function(paused){
	brickGameView.playWhenGameIsPaused();
	this.paused = paused;
}
Game.prototype.restart = function(){
	location.reload();
}
 
Game.prototype.resetBallAndPaddle = function(paddle, ball){
	ball.position.x = game.initialState.ballPosition.x;
	ball.position.y = game.initialState.ballPosition.y;
	brickGameView.updateBall(ball);
	ball.velocity = new Vector2(ballVelocity.x , ballVelocity.y);
 
	paddle.position.x = game.initialState.paddlePosition.x;
	paddle.position.y = game.initialState.paddlePosition.y;
 
	brickGameView.updatePaddle(paddle);
}
```

```javascript
//Global Variables
 
var leftWall = new Rect();
var rightWall = new Rect();
var topWall = new Rect();
var paddle = new Rect();
var ball = new Ball();
var star = new Star();
var bricksContainer = [[]];
var score = 0;
var seconds = 0;
var chances = 3;
var game;
var paddleSpeed = 40;
 
 
//bounding box for ball
var maxX = 800;
var minX = 80;
var maxY = 610;
var minY = 70;
var frameRate = 100;
var ballVelocity = new Vector2(20, -30);
var gridSize = 6;
var isGameStarted = false;
var isGameOver = false;
var deadBrickCount = 0;
 
//for stars display
var starDisplayInterval = 500;//in milli-seconds
var brickFallInterval = 1000;
var brickFallDestVal = 200;//in px/frame
var numberOfSplBricks = 4;
```

The key mechanics of our game are :

- Detecting ball collision with paddle and walls
- Detecting ball collision with bricks

##### Code snippet to check ball collision with paddle and walls 

```javascript
unction checkCollisionWithWalls(ballcx,ballcy,ballRadius,wallID,wall){
	var recX = wall.position.x;
	var recY = wall.position.y;
	var recWidth = wall.dimensions.width;
	var recHeight = wall.dimensions.height;
	var isXTrue = (ballcx + 2 * ballRadius  > recX && ballcx  - 2 * ballRadius <= recX + recWidth);
	var isYTrue = (ballcy  + 2 * ballRadius > recY && ballcy - 2 * ballRadius <= recY + recHeight);
	if( isXTrue && isYTrue){
		alert("colliding with : " + wallID);
	}
}
 
//sample call
checkCollisionWithWalls(ball.position.x, ball.position.y, ball.radius, "#leftWall",leftWall);
```

##### Code snippet to check ball collision with bricks

```javascript
function checkCollisionWithBrick(ballcx,ballcy,ballRadius){
	for(var i = 0; i < gridSize; i++){
		for(var j = 0; j < gridSize; j++){
			if(!bricksContainer[i][j].isDead){
				var  recX = bricksContainer[i][j].position.x;
				var  recY = bricksContainer[i][j].position.y;
				var  recWidth = bricksContainer[i][j].dimensions.width;
				var  recHeight = bricksContainer[i][j].dimensions.height;
				var isXTrue = (ballcx + ballRadius  > recX && ballcx  - ballRadius <= recX + recWidth);
				var isYTrue = (ballcy  + ballRadius > recY && ballcy - ballRadius <= recY + recHeight);
				if( isXTrue && isYTrue){
				alert("Colliding with brick " + i + " : " + j);
			}
		}
	}
}
 
//Sample call
checkCollisionWithBrick(ball.position.x, ball.position.y, ball.radius);
```

### Conclusion

The above documentation gives you an overall idea of key things necessary to get the whole project done. Try creating the game by yourself and feel free to check the complete reference project at BricksGame on github

### References

    Programming SVG Elements http://tutorials.jenkov.com/svg/index.html
    MVC Architecture for game like applications http://www.koonsolo.com/news/model-view-controller-for-games/
    Public Github Link to the SourceCode: https://github.com/sheikirfanbasha/BricksGame.git
