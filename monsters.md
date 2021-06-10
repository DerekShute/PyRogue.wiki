Monsters are of course represented by letters A - Z.  These letters are also the 'type' that guide index into the array of monster definitions and are used for other classification.

Monsters come from a template array.  The C code statically defines an array of Monsters 0-25 with predefined template values (some of which are empty).  I took that concept a Python step further and turned the initialization into a tuple of strings that contain key-value pairs.

When a monster is created the caller goes into the monster factory (not as cool as it sounds) with the ordinal type, which references into a list (tuple) of strings.  Each string defines one monster, and is a formatted set of key-value pairs.  It is broken by string separation magic into a dictionary by key-value (so "name=orc" becomes in part { 'name' : 'orc' }, and this is fed by kwargs magic into Monster() constructor.  The Monster class is a dataclass, so you're providing the initializer with the direct fields.

The whole point of this was to simplify the definition of specific monsters.  We will see if that is a success.  A side effect is that there is tinkering done to the Monster based on dungeon level and % chance to have an item that must be done before or after it goes into Monster().  This could be more simplified without the dataclass decorator but the full ramifications are unclear.

The level generator has a list (a string) of letters in 'toughness' order that is randomly selected from when generating a new monster.  This could probably be consolidated in a single place instead of the level generator and the monster generator.  Everything seems kind of related.
