In order to operate its signalling, this Add-on spawns an entity called the Signalling Server. This can remain as a silent and invisible entity at the world origin, or, if you like, you can assign it a model either of your own making or something that already comes in GMod, and define its positioning. That way, the entity can be a visual and audible part of your dispatching box at a specific location, or simply do its job unnoticed. It's a gimmick, but an optional one. Whether its a huge bank of relays clacking away, or a mainframe humming through the day, it's up to you. I suppose you could technically turn it into a flower pot that plays rickrolls, but you do you.

If you wish to have your signalling server visible, please set the following variables in your map's lua file:

``UF.ServerModel``
``UF.ServerPos``
and for the audio:
``UF.ServerSound``