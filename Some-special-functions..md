This mod is mostly bare-bones, and you have to mostly make your own functions to set the variables who controls the signal to the player. But there are some premade functions inside this mod.<br/>
We have **TMAST_fnc_signalPathingTimerEH**, **TMAST_fnc_signalShadowTimerEH**, **TMAST_fnc_signalScintillationTimerEH**, **TMAST_fnc_clr_signalPathingTimerEH**, **TMAST_fnc_clr_signalShadowTimerEH** and **TMAST_fnc_clr_signalScintillationTimerEH**.<br/>

**TMAST_fnc_signalPathingTimerEH**, this function will add mission event handler who runs on each frame, adding a random number to a counter, and if that counter becomes greater than a given number, it will select randomly what the value of the next start number shall be. Thereafter that it select randomly weighted between Multipathing and false. This will give you a situation where the GPS will shift randomly between multipathing and being normal.

**TMAST_fnc_signalShadowTimerEH**, this function is pretty similar to the function written about before, mostly the only difference here is that instead of setting the value between multipathing and false, you have it setting the value between blocked and false. 

**TMAST_fnc_signalScintillationTimerEH**, this function is pretty similar to the functions written about before, but instead of having only two different values it can select from, this one runs with the three different values the variable support: blocked, multipathing and false. 

Following this three functions, you have three clear up functions, these functions will remove the event handler and set the value of the variable to nil.

These function need to be run on the machine to the player or players who should be affected, so you need to [remoteExec](https://community.bistudio.com/wiki/remoteExec) these functions.

### TMAST_fnc_signalPathingTimerEH

`[timeEffect, pathErrorWeight, pathNormWeigth] remoteExec ["TMAST_fnc_signalPathingTimerEH", 0];`

TMAST_fnc_signalPathingTimerEH, has three optional arguments one can add when calling it. These do not need to be defined, and has default values defined in the function, but if you want to change how long the base countdown should be or how the two different choices should be weighted, then you can do it by adding your values to the argument in front of the function.

timeEffect: Is the value the counter need to reach before it select one of the two options, a higher number means longer time between the changes.<br/>
pathErrorWeight: This is the weight of the value of Multipathing, a higher number means more likely that Multipathing is selected.<br/>
pathNormWeigth: This is the weight of the value of false, a higher number means more likely that false is selected.

### TMAST_fnc_signalShadowTimerEH

`[timeEffect, blockWeigth, normWeigth] remoteExec ["TMAST_fnc_signalShadowTimerEH", 0];`

TMAST_fnc_signalShadowTimerEH, has like the previous function three optional arguments one can add when calling it. These do not need to be defined, and has default values defined in the function, but if you want to change how long the base countdown should be or how the two different choices should be weighted, then you can do it by adding your values to the argument in front of the function.

timeEffect: Is the value the counter need to reach before it select one of the two options, a higher number means longer time between the changes.<br/>
blockWeigth: This is the weight of the value of blocked, a higher number means more likely that blocked is selected.<br/>
normWeigth: This is the weight of the value of false, a higher number means more likely that false is selected.


### TMAST_fnc_signalScintillationTimerEH

`[timeEffect, lagWeigth, blockWeigth, normWeigth] remoteExec ["TMAST_fnc_signalScintillationTimerEH", 0];`

TMAST_fnc_signalScintillationTimerEH, instead of three optional arguments, it has four optional arguments one can add when calling it. These do not need to be defined, and has default values defined in the function, but if you want to change how long the base countdown should be or how the two different choices should be weighted, then you can do it by adding your values to the argument in front of the function.

timeEffect: Is the value the counter need to reach before it select one of the two options, a higher number means longer time between the changes.<br/>
lagWeigth: This is the weight of the value of Multipathing, a higher number means more likely that blocked is selected.<br/>
blockWeigth: This is the weight of the value of blocked, a higher number means more likely that false is selected.<br/>
normWeigth: This is the weight of the value of false, a higher number means more likely that false is selected.


### TMAST_fnc_clr_signalPathingTimerEH

`[] remoteExec ["TMAST_fnc_clr_signalPathingTimerEH", 0];`

This function do not have any arguments passed to it.

### TMAST_fnc_clr_signalShadowTimerEH

`[] remoteExec ["TMAST_fnc_clr_signalShadowTimerEH", 0];`

This function do not have any arguments passed to it.

### TMAST_fnc_clr_signalScintillationTimerEH

`[] remoteExec ["TMAST_fnc_clr_signalScintillationTimerEH", 0];`

This function do not have any arguments passed to it.