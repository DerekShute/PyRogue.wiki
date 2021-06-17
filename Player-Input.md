I had worked a bit with tcod_tutorial and figured out the AI subsystem attached to each Entity, but something about this never worked for the Player Entity.  You could Confuse a monster, but it would take metallurgy to have the Confusion AI model imposed on the Player.

So, here: The player has an AI.  When you go into Player.perform(), it invokes the AI.  Which takes the keyboard events that have been queued and translated into Actions.  When a Player gets confused, it overrides the PlayerInput with some other model.

Also allows everything to be driven by timer.  Keyboard events are queued and taken when the Player gets a perform() call.  That can be scheduled according to some internal queuing.