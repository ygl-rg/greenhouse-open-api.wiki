Notice condition is used by system to determine when to trigger an range notice for sensors.

### Procedures

1. go to notice conditions setting page by:

![](https://cloud.githubusercontent.com/assets/13267776/24195116/7d716da0-0f33-11e7-81fc-7236d235149c.png)

2. click refresh button to see all sensors you have: 

![](https://cloud.githubusercontent.com/assets/13267776/24195341/53589c4a-0f34-11e7-8794-3d147ffaba4c.png)

3. select sensors first and input the condition in the input box and press add button.

4. remove notice condition is similar with adding, just select sensors and press remove button.

&nbsp;


### Notice Condition Expression Format

 NCE (short for Notice Condition Expression) might be confused first but you will feel comfortable later on.

 NCE is a comparison expression which consists of an input value and some operators such as:

> 1. x > 1
> 2. x <= 2
> 3. x>1 and x<4
> 4. x between [10,20]
> 5. x not between [11, 20.5]

Every NCE will give us a bool value (1 for true and 0 for false)

x herein is an input value from sensor. System evaluate the NCE and trigger a notice when the value is true.

#### examples:

case 1: you want system trigger a notice for temperature below 40 degrees.

> You can input:

> x<40

> press add button

> once system notice the temperature is lower than 40 degrees, It will send you an RANGE notice.

case 2: you want to watch EC and make sure the EC is between 0.01 and 0.6

> You can input the NCE as:

> x not between [0.01, 0.6]

> once system notice the EC is out of range [0.01, 0.6], a notice will be triggered.

case 3: you want to watch the water level and make sure it is not below 15%

> You can input the NCE as:

> x < 15

> once system notice the water level is lower than 15%, a notice will be triggered.


#### Support operators

1. \>, \>=
2. <, <=
3. =
4. between [min value, max value]
5. not between [min value, max value]
6. and, or such as "x>1 or x<5", "x>=1 and x<6"


### Cautions

1. the NCE must contain x (x must be lowercase) otherwise it won't work. 
2. "or" expression is evaluated first, so If compound NCEs is used, for better human readability, use parentheses such as (x>1 and x<2) or (x between [0.1,0.2])
  