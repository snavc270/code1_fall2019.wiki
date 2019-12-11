#  Final! 
<br />

## Question 1 
#### Proofreading & syntax 
Fix the errors in the following code : (p.s. the code doesn't really do anything)

```
welcomeMsg; 
void setup() {
welcomeMsg = "welcome to the first midterm question!"

boolean isCodeGreat = true;

println = welcomeMsg;

println('now we'll do a loop and print the iterating value!');
for (i = 0; i++; i < 3) 
println("this is loop number " i);
}
flaot floatArray = new float[100]

}
void draw() {

if(isCodeGreat = true){
print(float array[0]); 
}
```

<br />


## Question  2
#### Dist 
Adjust the sketch so that the background toggles between white and black, and the circle is filled black when the mouse is inside the circle and white when it is outside of the circle.

![](https://github.com/snavc270/code1_fall2019/blob/master/finalGifs/question2.gif?raw=true)
```
int xPos, yPos; 
int size = 100; 
boolean circleClicked = false; 
float d; 

void setup(){
size(600, 600); 
xPos = width/2; 
yPos = height/2;
noStroke(); 
}

void draw(){

//calculate dist between the mouse and the center of the circle 

//if the mouse is inside the circle, fill the circle black 
otherwise, fill the circle white

if(circleClicked){
background(0); 
}else{
background(255);
}

println(circleClicked); 
ellipse(xPos, yPos, size, size); 
}

void mousePressed(){
// toggle the boolean from true / false if the mouse is inside of the circle
}
```
<br />

## Question 3 
#### Map 
Fix the map function for the background so it matches the example below. Map the xPos to seconds. 
![](https://github.com/snavc270/code1_fall2019/blob/master/finalGifs/question5.gif?raw=true)

```
float xPos, yPos; 
float r, g, b; 

void setup() {
size(600, 600); 
smooth();  
noStroke();
}

void draw() {

//draws background
for (int i = 0; i < width; i++) {
for (int j = 0; j < height; j++) {
float r = map(i, 255, 91, 0, width);
float g = map(j, 170, 33, 0, height);
stroke(r, g, 175);
point(i, j);
}
}

yPos = sin(radians(second()))*height; 


ellipse(xPos, yPos, 100, 100);
}
```
<br />

## Question 4 
#### Functions 
Fix the functions so that the addNumbers function returns the sum of two random integers and the returnAString function combines two strings. 

```
int n1, n2; 
int sum; 
String additionSentence; 

void setup(){
size(300, 300); 

n1 = int(random(0,10)); 
n2 = int(random(0,10)); 

sum =  ;

additionSentence = str(n1) + " + " + str(n2) + " = " + str(sum); 
text(additionSentence, width*.2, height/2); 

//display text from the return a string function 
}


int addNumbers(int num1, int num2){
//addition sentence here

return sumLocal; 
}

//fix the function errors here
String returnAString(String string1, string2){
String combinedString = string1 + string2; 

} 
```

<br />


## Question 5 
#### Input & Switch
Fix the sketch so that the scene number increases with the right arrow key and decrease with the left arrow key. When you get to the end of the scenes, the screneNumber should start back at 0. (The logic for this is already there for you).
![](https://github.com/snavc270/code1_fall2019/blob/master/finalGifs/question5.5.gif?raw=true)
```
int sceneNumber = 0; 

void setup(){
size(600, 600); 

}

void draw(){

//write a switch for your scenes

if(sceneNumber < 0){
sceneNumber = 3; 
}

if(sceneNumber > 3){
sceneNumber = 0; 
}

fill(255); 
text("the scene number is: " + str(sceneNumber), 100, 100); 


}

//use the void keyPressed functions to increase the scene number with the 
//right key and decrease the screen number with the left key 
void scene0(){
background(255, 0, 255); 
}

void scene1(){
background(0, 0, 255); 
}

void scene2(){
background(0, 255, 255); 
}

void scene3(){
background(255, 0, 0); 
}
```
<br />

## Question 6 
#### Loops 
Fix the for loop so that it prints out the product of even integers from 2-10. 
![](https://github.com/snavc270/code1_fall2019/blob/master/finalGifs/Question9.png)
```
void setup(){
size(600, 600); 

}

void draw(){
background(0); 

for(int i = 2){
for(int j = 2)
text(str(), i*50, j*50); 
//hint : str() converts an integer to a string
}
}
}
```
<br />

## Question 7 
#### One-dimensional arrays 
Replicate the following example, you should have a string array and change the color of the strings when the mouse hovers over it. 
![](https://github.com/snavc270/code1_fall2019/blob/master/finalGifs/question7.gif?raw=true)
```
numStrings = 7; 
float[] stringsX= new float[numStrings]; 
float[] stringsY = new float[numStrings]; 

void setup() {

size(700, 100); 
smooth(); 

int spacing = width / numStrings; 
for (int i=0; i<numStrings; i++) {
stringsX[i] = 50 + i*spacing; 
stringsY[i] = 50;
}
}

void draw() {
background(255); 
for (int i=0; i<numStrings; i++) {
if (dist(mouseX, mouseY, stringsX[i], stringsY[i])<50) {

} else {

}
}
}
```

<br />

## Question 8 
#### Two-dimensional arrays 
The following code has a 2-dimensional array setup to draw a space invader. Fix the nested for loops to produce the following drawing. 
![](https://github.com/snavc270/code1_fall2019/blob/master/finalGifs/question11.png?raw=true)

```
int grid[][] = {{0, 0, 1, 0, 0, 0, 0, 0, 1, 0, 0}, 
{0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0}, 
{0, 0, 1, 1, 1, 1, 1, 1, 1, 0, 0}, 
{0, 1, 1, 0, 1, 1, 1, 0, 1, 1, 0}, 
{1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1}, 
{1, 0, 1, 1, 1, 1, 1, 1, 1, 0, 1}, 
{1, 0, 1, 0, 0, 0, 0, 0, 1, 0, 1}, 
{0, 0, 0, 1, 1, 0, 1, 1, 0, 0, 0}
};
int rows = 8, cols = 11; 
int size; 
int xPos, yPos; 

void setup(){
size(600, 600); 
background(255); 
noStroke(); 


xPos = 200; 
yPos = 200; 
}

void draw(){

for(int i = 0; i < rows; i++){
for(int j = 0; j < cols; j++){
if(grid [i][j] == 1){
fill(0);
}else{
fill(255); 
}  
rect(xPos,yPos, size, size); 
}
}
}
```
<br />

## Question 9 
#### Classes 
Create a class for your space invader. The class should have a display method, a move method that randomly moves the invader. Create one instance of your invader. 
![](https://github.com/snavc270/code1_fall2019/blob/master/finalGifs/question12.gif?raw=true)
```
void setup() {
size(600, 600); 

noStroke(); 
}

void draw() {
background(255); 

}

class Invader {
int grid[][] = {{0, 0, 1, 0, 0, 0, 0, 0, 1, 0, 0}, 
{0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0}, 
{0, 0, 1, 1, 1, 1, 1, 1, 1, 0, 0}, 
{0, 1, 1, 0, 1, 1, 1, 0, 1, 1, 0}, 
{1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1}, 
{1, 0, 1, 1, 1, 1, 1, 1, 1, 0, 1}, 
{1, 0, 1, 0, 0, 0, 0, 0, 1, 0, 1}, 
{0, 0, 0, 1, 1, 0, 1, 1, 0, 0, 0}
};
int rows = 8, cols = 11; 
int size = 10; 
float xPos, yPos;

Invader(float _xPos, float _yPos) {

}

void display() {

}

void move() {
float r = random(0, 1);
if(r <= .25){
xPos ++; 
}
//finish the logic here! 
}
```
<br />

## Question 10
#### ArrayLists 
Create an array list to store your invaders. Add a new invader object to your array list every 60 frames. 
![](https://github.com/snavc270/code1_fall2019/blob/master/finalGifs/question13.gif?raw=true)
<br />

## Question 11 
#### Trig functions 
Fix the example code so that your ellipse moves in the wave pictured below. The wave's amplitude should grow larger as the xPos increases, and bounce from left to right. Hint use map() for the amplitude. 
![](https://github.com/snavc270/code1_fall2019/blob/master/finalGifs/question14.gif)

```
int size = 50; 
float xPos = size/2, yPos; 
int xDirection = 1; 
float theta; 
float ampl; 

void setup(){
size(800, 600); 

}
void draw(){
background(0); 

theta += .05; 

//create boundaries for your xPos 

xPos += xDirection; 

//use the map function for ampl 

//fix yPos 
yPos = sin(theta); 

fill(255); 
ellipse(xPos, yPos, size, size); 
}
```
<br />

## Question 12 
#### PVectors 
Fix the code so that the square jumps whenever the up arrow is pressed. Make sure the square cannot jump multiple times while it is already jumping. 

![](https://github.com/snavc270/code1_fall2019/blob/master/finalGifs/question15.gif?raw=true)
```
PVector position; 
PVector velocity; 
PVector gravity; 

int ground = 400; 
boolean jumping = false; 
boolean pressed; 

void setup(){
size(600, 600); 
rectMode(CENTER); 

//initialize values for your PVectors. HINT your y position should be the ground, initially the square is not moving, and gravity only accelerates in the y direction

noStroke(); 
}

void draw(){
background(28, 128, 255); 

fill(28, 255, 170); 
rect(width/2, ground+125, width, 200); 

move();  

fill(255); 
rect(position.x, position.y, 50, 50); 
}

void keyPressed(){
if(key == CODED){
if(keyCode == UP){
//conditional statement, if the square is not already jumping => then jump
}
}
}  
void move(){
//update your position 
//apply gravity 
}

void jump(){
velocity.y = -15; 
velocity.add(gravity); 
jumping = true; 
}

void addGravity(){
if(position.y < ground){
velocity.add(gravity); 
}else{
position.y = ground; 
velocity.y = 0; 
jumping = false; 
}
}
```
<br />

## BONUS 
1. Push your code through the command line to your github repository - 5 points (uploading manually does NOT count)
2. Complete the "space invaders" example to include a player, shots, collision detection with space invaders, and a score - 10 points  
