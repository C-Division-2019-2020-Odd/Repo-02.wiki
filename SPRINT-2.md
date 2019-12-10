# BOTTLE HANDLING AND MOVING UNIT
### ![](https://github.com/C-Division-2019-2020-Odd/Repo-02/blob/master/bottle%20moving%20system.jpg)

For this system we have another dc motor of 60 rpm .we have used cloth for conveyor belt.there is another relay nmdule to control motor.here we have used two IR sensors one to sense bottle at capping section and to stop bottle to indicate capping is done.we also used acrylic sheet of 3mm thickness for conveyor belt. 

  
## FABRICATION PLAN

| MATERIALS | USED FOR |
|--|--|
| Rubber tube | conveyor belt |
| Bandage | cover rubber tube |
| Acrylic sheet | conveyor base |
| Foam sheet | Side bar to hold the bottle |
| DC motor | run conveyor belt|


### PROGRAM
digitalWrite(3,LOW);  
  digitalWrite(4,HIGH); 
digitalWrite(5,HIGH);
digitalWrite(6,HIGH);
digitalWrite(3,LOW);  
  digitalWrite(4,HIGH); 
if(digitalRead(9)==0)
{Serial.println(digitalRead(9));
  digitalWrite(3,HIGH);
  digitalWrite(4,HIGH);
}
if(digitalRead(9)==1)
{
  digitalWrite(3,LOW);
  digitalWrite(4,HIGH);
}

