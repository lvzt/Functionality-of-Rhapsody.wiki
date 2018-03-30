This section is showing how to do automatic animation.

1. Create a new project and add a new block in BDD (Block definition diagram)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/01.png)

2. Add a new state diagram to the block (right click the block and select Add New -> Statechart)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/02.png)
 
3. Add a new reception in the block (right click the block in browser and select Add New -> Blocks -> Reception)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/03.png)
 
4. Fill in the reception event name and select Yes to create new one
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/04.png)
 
5. Create two more using the same method (right click the Operation package and select Add New -> Reception)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/05.png)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/06.png)
 
6. Add four state in the state diagram and one initial point and end point
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/07.png)
 
7. Connect the state and set the trigger (add transition line then right click and select Feature… then select a reception in Trigger)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/08.png)
 
8. Add trigger in same method to another two transition lines
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/09.png)
 
9. Initialize the block (in BDD right click the block and select Make an Object)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/10.png)
 
10. Open the component configuration window (expand the Component package and right click the DefaultConfig then select Feature…)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/11.png)
 
11. Choose correct settings (click the Settings label and select Animation for Instrumentation mode and select Web Enabling then click OK)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/12.png)
 
12. Execute the model (click the Generate/Make/Run button and click Yes to create the directory)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/13.png)

![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/14.png)

13. Run the model (click the run button)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/15.png)
 
14. Open the animated diagram (select Tools -> Animated Statechart and select initialized block in the new window then click OK)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/16.png)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/17.png)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/18.png)
 
15. Verify the action (click the Event Generator and select the first reception to trigger the transition of state then click Generate)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/19.png)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/20.png)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/21.png)
 
16. Verify the other two actions (select second and third reception then click Generate)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/22.png)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/23.png)

17. End the animation (click Stop button)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/24.png)
 
18. Add an configuration file for automatic animation (create a file - omanimator.cfg in Rhapsody project folder)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/25.png)

19. Add code for automatic animation in the file (use text editor to open the file and add code then save it and close the file)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/26.png)

Code:

`//================================================`

`// Run with animation off to create all objects`

`go idle`

`// Switch animation back on`

`display`

`System->GEN(sysevent1())`

`go idle`

`System->GEN(sysevent2())`

`go idle`

`System->GEN(sysevent3())`

`//go event`

`go idle`

`go idle`

`// Run continuously`

`go`


20. Run Rhapsody model again (click the Run button then model will be executed and all events will be automatically triggered)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/113.png)
![](https://github.com/lvzt/Functionality-of-Rhapsody/blob/master/image/27.png)

Reference:
https://www.ibm.com/support/knowledgecenter/SSB2MU_8.2.1/com.ibm.rhp.animation.doc/topics/rhp_r_dm_animtn_scripts_cmmd_types.html
