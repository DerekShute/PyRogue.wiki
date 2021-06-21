Combat is a blast from the past.

Not only are all the components D&D-compatible, but the logic goes to some hoops to remain compatible.  You see some pseudo-THAC0 calculations in there that were probably real clever circa 1983 but right now seem like makework.  But whatever.  I've got 2.X GHz cooking away to simulate a couple of die rolls and a table lookup.

The damage string (part of the Stats) defines the number of attacks and is in a 'AxB/CxD/ExF' format, where each slash separates a multiple attack and the contents inside are in COUNTxSIDES die roll format.  The hit probability is derived from the monster/player level.

Both of these factors are subject to bonuses/penalties based on player/monster strength, according to two charts.

Fighting is done using the Stat fields but there are adjustments based on player equipment and so forth that are totally not buried in abstractions.  So it is a little weird to read.

It shouldn't make any inherent difference if Monster attacks Player or Player attacks Monster or Monster attacks Monster: each entity is responsible for fielding inquiries about the major combat values of Hit Chance, Damage/#Attacks, with the only thing on the side being special effects such as level drain or confusion or entrapment that I have yet to figure out.