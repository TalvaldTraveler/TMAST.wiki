One way we can divide the different errors in the GPS signals this mod is simulating, are into the two categories blocked and shifted signals.

### Blocked signals
**Blocked signals** will lead to the GPS screen showing just an empty grid background with the text no connection. Above, in the header who shows the time, direction and coordinates, the text will instead now show the text null. 

<img width="992" height="641" alt="image" src="https://github.com/user-attachments/assets/506f8baa-ffa2-45f9-a981-1f05a51667dc" />

If a player, who has their signals blocked, open up theirs AV terminal, they will be meet with a blacked out screen, and any attempt to connect to an UAV will end with the player getting disconnected. Any connected UAVs will also be disconnected from the player who has their signal blocked. 

<img width="1920" height="643" alt="image" src="https://github.com/user-attachments/assets/027036f0-9ef2-4273-9127-e6d9b1a10681" />

If a player, who has their signals blocked, open up the artillery screen for an artillery, they will be meet with a blacked out screen and a lot of the information about the aiming will be nulled out.

<img width="1036" height="775" alt="image" src="https://github.com/user-attachments/assets/ca678ab6-ab66-4afb-bd58-a07533f8d2f8" />

But, it's not only players who can have their signals blocked, UAVs can also have their signal blocked. Any player who are connected to an UAV who get their signals blocked, will disconnect and one can't connect to it in the AV terminal.

In this add-on there is 3 to 4 possible cases of blockers.
The first one is the added script from the mod [No GPS Under Water](https://steamcommunity.com/sharedfiles/filedetails/?id=3375802353), this script if called, will let you block the gps signal for players who are under water. Beside this script, the 3 cases for blocked signals are:

[Jamming](https://github.com/TalvaldTraveler/TMAST/wiki/Using-this-mods-variables#tmast_gpsjammed)<br/>
[Signal Shadow](https://github.com/TalvaldTraveler/TMAST/wiki/Using-this-mods-variables#tmast_gpsshadow)<br/>
[Scintillation](https://github.com/TalvaldTraveler/TMAST/wiki/Using-this-mods-variables#tmast_gpsscintillation)<br/>

_Jamming_, signals are drowned out by someone overwhelming it with other signals, often from a conscious action, but sometime an unconscious action can also be a source.  

_Signal shadow_, signals are blocked physical, ether from geography or man made structures. For example a deep valley in the north can lie in a signal shadow because of the mountains around blocks the signals from the satellites. Or, if you are inside a dense city landscape with high big buildings, the signal can also be blocked.

_Scintillation_, signals are ether blocked or destroyed by solar activity. The waves/particles from the sun, impact the signals sent from the satellites around the earth and make it so they don't get to the GPS receiver. 


### Shifted signals
**Shifted signals** will lead to the GPS screen showing wrong information, and the text in the header will also be wrong. 

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5acb48a8-c595-4118-ab4e-6748a62f620d" />

If a player, who has their signals shifted, enters their AV terminal, they may see that their information has been doubled.

<img width="1496" height="765" alt="image" src="https://github.com/user-attachments/assets/ae7b624d-1e48-4a2e-b278-e11479ba4e0c" />

Information presented may also be wrong.

Sadly, the artillery computer are pretty hard-coded, so there is not much visual added to the map, but the information in the text may be wrong, based on what type shifted signals one have.

UAVs can also have their signals shifted, here the information they send to the player in the AV terminal for example, will be wrong.

There is 3 to 4 types of shifted signals in this mod, they are as follows:

[Signal Shadow](https://github.com/TalvaldTraveler/TMAST/wiki/Using-this-mods-variables#tmast_gpsshadow)<br/>
[Scintillation](https://github.com/TalvaldTraveler/TMAST/wiki/Using-this-mods-variables#tmast_gpsscintillation)<br/>
[Spoofing](https://github.com/TalvaldTraveler/TMAST/wiki/Using-this-mods-variables#tmast_gpshacked)<br/>

_Multipathing_, signals are shifted because signals sent out from the satellite may be reflected in the landscape or in objects so it ends up being picked up by the GPS. These signals may have changed a little bit by its traveler, but one of the problem is that this signals are often a little bit later than the signals sent with the main path. 

_Scintillation_, signals are shifted because solar activity. The waves/particles from the sun, impact the signals sent from the satellites around the earth and make it so they change a little bit, get multipathed or get slowed down before the signal reach  the GPS receiver. 

_Spoofing_, this mod tries to simulate two ways of spoofing. One way there the position are specific defined and the GPS will show that location, or follow a specific object. The other way is shifted position, where the shown position are shifted maybe some meters or clicks.


   