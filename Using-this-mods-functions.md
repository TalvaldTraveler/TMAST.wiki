So, you want to use this mod. This guide will introduce you to the different functions you can use to control the GPS, AV terminal and AC.


### TMAST_fnc_setUpJammer

This function lets you set up a basic script that checks whether a player is inside an area defined by a marker. If they are inside this area, they may be jammed if they belong to a side or group you have defined as the target. To disable the jamming, players must locate a specific object and either interact with it to turn it off or destroy it. You can also choose whether the script should run immediately when you call this function, or only after someone interacts with the object to activate it. The marker will be created when the jamming setup begins, either when the function is called or when a start interaction has happen.

This function should be called on the server, and only on the server, since it has global effects.

When calling this function, you can provide up to six arguments. The first argument is required, while the remaining five are optional.

`[Jammer, targets, size, active, switch, dynamic] call TMAST_fnc_setUpJammer;`

Jammer - This is the object that will act as the jammer, and it will receive an add action to stop the jamming when this function is called. If the object is destroyed, the jamming will stop. This argument is required for the function to work and if no valid object is provided, the function will not function.

targets - This can be a side, group, an array of players or allPlayers. Default value is allPlayers. This argument define who should be affected by the jamming and this argument is optional.

size - This should be a number. Default value is 2500. This argument define the size of the area who is going to be affected by the jamming and this argument is optional. 

active - This is a boolean, default value is true. This argument define if the jamming script should start when this function are called, if set false, then the script needs to be triggered to start.

switch - This is a boolean, default value is false. This argument define if an add action should be added to the jamming object letting one start or restart the jamming script if the jamming is turned off. 

_Note, turning both active and switch to false do not make sense, one should atleast be true. _

dynamic - This is to a boolean, default value is false. This argument define if the jamming area should follow the jamming object, this is mostly used if the object is a moveable object. If it will not move, there is no point to set this to true. 


### TMAST_fnc_setUpHacker

This function lets you set up a basic script that checks whether a player is inside an area defined by a marker. If they are inside this area, they may be spoofed if they belong to a side or group you have defined as the target. To disable the spoofing, players must locate a specific object and either interact with it to turn it off or destroy it. You can also choose whether the script should run immediately when you call this function, or only after someone interacts with the object to activate it. The marker will be created when the spoofing setup begins, either when the function is called or when a start interaction has happen.

This function should be called on the server, and only on the server, since it has global effects.

When calling this function, you can provide up to seven arguments. The first argument is required, while the remaining six are optional.

`[Spoofer, targets, size, active, switch, spoofedTarget, dynamic] call TMAST_fnc_setUpHacker;`

Spoofer- This is the object that will act as the spoofer, and it will receive an add action to stop the spoofing when this function is called. If the object is destroyed, the spoofing will stop. This argument is required for the function to work and if no valid object is provided, the function will not function.

targets - This can be a side, group, an array of players or allPlayers. Default value is allPlayers. This argument define who should be affected by the spoofing and this argument is optional.

size - This should be a number. Default value is 2500. This argument define the size of the area who is going to be affected by the spoofing and this argument is optional. 

active - This is a boolean, default value is true. This argument define if the spoofing script should start when this function are called, if set false, then the script needs to be triggered to start.

switch - This is a boolean, default value is false. This argument define if an add action should be added to the spoofing object letting one start or restart the spoofing script if the spoofing is turned off. 

_Note, turning both active and switch to false do not make sense, one should atleast be true. _

spoofedTarget - This should be an object. Default value is the spoofer. But it can be an other object. This defines what the GPS should follow instead of the player.

dynamic - This is to a boolean, default value is false. This argument define if the spoofing area should follow the spoofer object, this is mostly used if the object is a moveable object. If it will not move, there is no point to set this to true. 

### TMAST_fnc_setUpSpoofer

This function lets you set up a basic script that checks whether a player is inside an area defined by a marker. If they are inside this area, they may be spoofed if they belong to a side or group you have defined as the target. To disable the spoofing, players must locate a specific object and either interact with it to turn it off or destroy it. You can also choose whether the script should run immediately when you call this function, or only after someone interacts with the object to activate it. The marker will be created when the spoofing setup begins, either when the function is called or when a start interaction has happen.

This function should be called on the server, and only on the server, since it has global effects.

When calling this function, you can provide up to seven arguments. The first argument is required, while the remaining six are optional.

`[Spoofer, targets, size, active, switch, spoofedData, dynamic] call TMAST_fnc_setUpSpoofer;`

Spoofer- This is the object that will act as the spoofer, and it will receive an add action to stop the spoofing when this function is called. If the object is destroyed, the spoofing will stop. This argument is required for the function to work and if no valid object is provided, the function will not function.

targets - This can be a side, group, an array of players or allPlayers. Default value is allPlayers. This argument define who should be affected by the spoofing and this argument is optional.

size - This should be a number. Default value is 2500. This argument define the size of the area who is going to be affected by the spoofing and this argument is optional. 

active - This is a boolean, default value is true. This argument define if the spoofing script should start when this function are called, if set false, then the script needs to be triggered to start.

switch - This is a boolean, default value is false. This argument define if an add action should be added to the spoofing object letting one start or restart the spoofing script if the spoofing is turned off. 

_Note, turning both active and switch to false do not make sense, one should atleast be true. _

spoofedData - This should be an array of two numbers. Default value is the [313,67]. The first number is the distance from the real position the shifted position should be, the second number is the direction from the real position.

dynamic - This is to a boolean, default value is false. This argument define if the spoofing area should follow the spoofer object, this is mostly used if the object is a moveable object. If it will not move, there is no point to set this to true. 