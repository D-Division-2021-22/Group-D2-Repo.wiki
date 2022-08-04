# VIRTUAL IMPLEMENTATION (3D MODEL) -
![Screenshot (37)](https://user-images.githubusercontent.com/105410071/182752001-6ba1263f-3db2-4400-9c7b-be2019bdbf63.png)

![Screenshot (36)](https://user-images.githubusercontent.com/105410071/182751944-b95c17de-e66a-4b39-a52d-31bc60a77b0f.png)


# VOLUME AND MASS -
 Total volume of the model is =1.66m^3.
## mass calculation:
Mass=M=density * volume* 
### For metal(steel): 
* M=1.66 * 7.8 
* M=12.95kg.
### For wood:
* M=1.66 * 1.2 
* M=2kg.
### For acrylic:
* M=1.66 * 1.19
* M=2kg
### Mass of Roller : 
M=0.125 grams 

### Force:  
frictional force=0.47 * 0.125   (0.47 is the coefficient of friction for steel and iron)
 = 0.05kg

F=f + m

 =0.05 + 0.125

 =0.175Kg

### Torque: 
T=0.175 * 0.95 * 1.2     (1.2 is factor of safety)
=0.199 Kg-cm

-> Motor Required according to the calculation is of 1000 rpm
-> but according to our requirement we are selecting a motor of 10 rpm.

### Adaptor selection

## for actuators : 

-> Servo motor current is of 650mA

-> DC motor current is of 300mA

-> Total current is (2*650+300)*1.5=2400mA

____ ADAPTOR NEEDED FOR ACTUATORE IS 12 V AND 2.5 AMPS ____

## for sensors :

->current through arduino is 200mA

->current through Lcd is 200mA

->current through IR sensor is 200mA

-> Total current is (2*200+200+200)*1.5=1200mA

____ ADAPTOR NEEDED FOR ACTUATORE IS 5 V AND 1.5 AMPS ____




  

