# 🌟 Live Testing Tutorial 🌟 
### 🚨 **NO LIVE TESTING UNTIL MECHANISMS ALL SIMULATED** 🚨


***

### 1. Read the yams docs on Live Testing

> [YAMS Docs](https://yagsl.gitbook.io/yams/documentation/details/integrations)
<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/d9e421fe-9d92-4265-956f-751edb8be864" />

***

### 2. Create a branch on the Buntings Dashboard Repo for the layout you are creating
<img width="700" height="225" alt="image" src="https://github.com/user-attachments/assets/e0771132-c8d5-4f01-a895-222c644d09ce" />

 ***

### 3. Open Elastic and create a new tab named 'MechanismNameHere'_Tuning

### 4. In a new branch on Good_Will_Bunting, create a way to better control your mechanism. A slider might be advisable and could be implemented with something like this:
```Java
Shuffleboard.getTab("Intake_Roller_Tuning")
   .add("Roller Speed (rad/s)", 0)
   .withWidget(BuiltInWidgets.kNumberSlider)
   .withProperties(Map.of("min", -2, "max", 2)) // specify widget properties here
   .getEntry();
```
 > I would call this branch something like "intakeRollersDashboardSlider"

### 5. Under your new tab, click add widget and navigate to 
`NT:/SmartDashboard/MECHANISM_NAME/Commands/SUBSYSTEM_NAME/Live Tuning`
> drag button to window

![image](https://github.com/user-attachments/assets/743a2603-37d5-432d-9e76-f0d8d52259dd)

### 6. Once the button is pressed, all the values for the subsystem can be tuned under something like `NT:/Tuning` at the very bottom of the menu

### 7. Drag all necessary widgets from the Tuning dropdown for your mechanism
 > Consider items like PIDs, feedforwards, limits, and setpoints or velocities depending on mechanism type

### 8. With advantage scope open, find the mechanism and watch it in a new mechanism tab while you fine tune the values
 > See [[Tuning PIDs]]