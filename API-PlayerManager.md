# Documentation
PlayerManager is a class that provides the ability to read, or modify many of the players settings inside of NPCPolice.

 * **Author:** Sir_Nutty (Bruce Johnson)
 * **Since:** 2.1.1

## `public CURRENT_STATUS getCurrentStatus()`

This method provides access to the players current wanted status.

 * **Returns:** <code>CURRENT_STATUS</code> returns an enumeration flag that

     defined the users current status.

     <p>
 * **Since:** 2.1.1

     <p>

## `public CURRENT_STATUS getPriorStatus()`

This method provides access to the players prior wanted status.

 * **Returns:** <code>CURRENT_STATUS</code> returns an enumeration flag that

     defined the users prior status.

     <p>
 * **Since:** 2.1.1

     <p>

## `public void setCurrentStatus(CURRENT_STATUS newStatus)`

This method provides access to set the players current wanted status.

 * **Parameters:** `newStatus` — Set the players current wanted status

     <p>
 * **Since:** 2.1.1

     <p>

## `public Double getCurrentBounty()`

This method provides the users current bounty value.

 * **Returns:** <code>Double</code> returns the current value of the users bounty

     level.

     <p>
 * **Since:** 2.1.1

     <p>

## `public void changeBounty(Double newBounty)`

This method provides access to increase or decrease the users current bounty level<br> <strong>Use negative values to decrease the users bounty</strong>

 * **Parameters:** `newBounty` — Set the players current bounty level

     <p>
 * **Since:** 2.1.1

     <p>

## `public void clearBounty()`

This method provides the ability to set the users bounty to 0<br>

 * **Since:** 2.1.1

     <p>

## `public void changeTime(int seconds)`

This method provides access to increase or decrease the users current jail time (on top of bounty)<br> <strong>Use negative values to decrease the users time</strong>

 * **Parameters:** `seconds` — Set the players current bounty level

     <p>
 * **Since:** 2.1.1

     <p>

## `public int getTime()`

This method provides access to increase or decrease the users current jail time (on top of bounty)<br> <strong>Use negative values to decrease the users time</strong>

 * **Returns:** <code>Integer</code> returns the current value of the users time

     value

     <p>
 * **Since:** 2.1.1

     <p>

## `public void setTime(int seconds)`

This method provides access to set the users current jail time (on top of bounty)<br> <strong>This sets the value to a specific value</strong>

 * **Parameters:** `seconds` — Set the players current bounty level
 * **Since:** 2.1.1

     <p>

## `public void clearWanted()`

This method provides the ability to clear the users wanted level<br>

 * **Since:** 2.1.1

     <p>

## `public void addWantedReason(Wanted_Information wantedInfo)`

This method provides the ability to add a new item to the users wanted reasons<br>

 * **Parameters:** `wantedInfo` — Pass a wanted_information object to append to the users wanted

     reasons

     <p>
 * **Since:** 2.1.1

     <p>

## `public Date getLastArrest()`

This method provides access to the users last date/time being arrested<br>

 * **Returns:** <code>Date</code> returns a date object referencing the last

     system date that the user was arrested

     <p>
 * **Since:** 2.1.1

     <p>

## `public Date getLastEscape()`

This method provides access to the users last date/time they escaped<br>

 * **Returns:** <code>Date</code> returns a date object referencing the last

     system date that the user escaped

     <p>
 * **Since:** 2.1.1

     <p>

## `public void clearLockedInventory()`

This method will clear a users locked up inventory. This is items that were confiscated at the time of arrest.

 * **Since:** 2.1.1

     <p>

## `public void returnLockedInventory()`

This method will return a users locked up inventory. This is items that were confiscated at the time of arrest.

 * **Since:** 2.1.1

     <p>

## `public boolean hasLockedInventory()`

This method will clear a users locked up inventory. This is items that were confiscated at the time of arrest.

 * **Returns:** <code>true</code> The player has items currently locked up in the

     jails inventory system<br>

     <code>false</code> The player has no items pending in the jails

     inventory system
 * **Since:** 2.1.1

     <p>

## `public Double distanceToJail()`

This method will provide a squared distance to the closest configured jail

 * **Returns:** <code>Double</code> Number of blocks to the closest jail
 * **Since:** 2.1.1

     <p>

## `public void arrestPlayer()`

This method will send a player to the nearest configured jail

 * **Since:** 2.1.1

     <p>

## `public void releasePlayer()`

This method will release a player from jail

 * **Since:** 2.1.1

     <p>

## `public Double getBountyPerSecond()`

This method will return the number of bounty currently being awarded to this player per second<br> <strong>Negative numbers are lowering the users bounty, where as positive are adding onto it</strong>

 * **Returns:** <code>Double</code> Returns the number of bounty currently being

     awarded/subtracted per second to this player
 * **Since:** 2.1.1

     <p>

## `public Double getBountPerSecond()`

 * **Deprecated**