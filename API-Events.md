BountyChangedEvent is a class that gets passed upon a users bounty level being changed

 * **Author:** Sir_Nutty (Bruce Johnson)
 * **Since:** 2.1.1

## `public Player getPlayer()`

This method provides access get the player the event was rasied for.

 * **Returns:** <code>Player</code> returns the player who triggered this event

     <p>
 * **Since:** 2.1.1

     <p>

## `public double getBounty()`

This method provides access get the amount of bounty changed

 * **Returns:** <code>Double</code> returns the amount of bounty modified

     <p>
 * **Since:** 2.1.1

     <p>

## `public JAILED_BOUNTY getBountyReason()`

This method returns the reason for the bounty change.

 * **Returns:** <code>JAILED_BOUNTY</code> Enum flag that defines the bounty change reason

     <p>
 * **Since:** 2.1.1

     <p>

## `public PlayerManager getPlayerManager()`

This method returns the the players PlayerManager for further interaction

 * **Returns:** <code>PlayerManager</code> An object that allows interaction with the triggering player

     <p>
 * **Since:** 2.1.1

     <p>