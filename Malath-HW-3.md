float ran = random(0,500);
int moveX= 0;
int moveY= 40;
float x = 0; 
float target= 300; 


void setup() {
  size (500,500);



}

void draw () {
  

  sky();
  sun();
  ground();
 

  
  moveX= mouseX;
  moveY= mouseY;
}




void sky (){
  float b= map(mouseX,20,width,220,250);
float g = map(0,mouseY,width,200,250);
 
  noStroke();
  fill (40,g,b);
  //background(0,set,rise);
  rect(0,0,500,400);
  
  
}

void ground (){
  noStroke();
  fill(#5A4A2B);
  rect (0,400,500,400);
   
}
void sun() {
  x= lerp(x,target,0.1);
  fill(#FBFF3B);
  


  ellipse(target,200,100,100);
    ellipse(x,200,100,100);
  //ellipse (moveX,moveY,ran,ran);

}