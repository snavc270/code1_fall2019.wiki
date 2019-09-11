void setup()
{
  
  size(900,900);
  background(0);
  
  frameRate(3);
  
}


void draw(){
  noStroke();
  background(#B5A0E5);
  fill (#FAFAFC);
  rect(300,400,20,355);
   rect(600,400,20,355);
   //to get 2 diffent objects to move randomly, make 2 variables of the same size n make it random
   float r = random(50,200);
   float r1= random(50,200);

   if(mousePressed){ 
   fill(#F2181C);
 }else{
   fill(400,59,255); 
 }
   
   ellipse(310,380,r,r);
fill(#6F66A5);
if (mousePressed)
{ ellipse(mouseX,mouseY,r1,r1);
} else
{ellipse(610,380,r1,r1); 
}
  

   
  
  
  
}