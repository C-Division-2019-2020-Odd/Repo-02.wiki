# Bottle capping unit
![](https://github.com/C-Division-2019-2020-Odd/Repo-02/blob/master/capping%20system.jpg)

It consists of only one dc motor of 60 rpm.it has one metallic thread rod to move motor up and down.and for this we have used two acrylic sheets of 4mm.we also used one relay module to control dc motor.there is one chuck to cap the bottle.

| MATERIALS | USED FOR |
|--|--|
|acrylic sheet| base and the middle plane|
|nut | nut and bolt mechanism |
| thread rod | in place of bolt in nut and bolt mechanism|
| DC motor | up and down movement of chuck |
| chuck | capping |
 


### PROGRAM
if(digitalRead(8)==0)
   {
    Serial.println(digitalRead(8));
    digitalWrite(3,HIGH);
    digitalWrite(4,HIGH);
    digitalWrite(5,LOW);
    digitalWrite(6,HIGH);
    delay(4000);
   digitalWrite(5,HIGH);
    digitalWrite(6,LOW);
    delay(2000);
}
digitalWrite(5,HIGH);
digitalWrite(6,HIGH);