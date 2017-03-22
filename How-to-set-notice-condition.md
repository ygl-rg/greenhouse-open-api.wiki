Notice condition is used by system to detect when to trigger an range notice for sensors.

### Procedures

1. go to notice conditions setting page by:

![](https://cloud.githubusercontent.com/assets/13267776/24195116/7d716da0-0f33-11e7-81fc-7236d235149c.png)

2. click refresh button to see all sensors you have: 

![](https://cloud.githubusercontent.com/assets/13267776/24195341/53589c4a-0f34-11e7-8794-3d147ffaba4c.png)

3. select sensors first and import the condition in the input box and press add.

4. remove notice condition is similar with adding, just select sensors and press remove button.

&nbsp;


### Notice Condition Expression Format

 NCE (short for Notice Condition Expression) might be confused first but you will feel comfortable later on.

 NCE is an comparison expression such as:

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
