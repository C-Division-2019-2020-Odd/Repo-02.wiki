# BOTTLE HANDLING AND MOVING UNIT
### ![](https://github.com/C-Division-2019-2020-Odd/Repo-02/blob/master/bottle%20moving%20system.jpg)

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

