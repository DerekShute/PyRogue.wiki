When you see this in C code:

    switch (no_food > 3 ? 2 : pick_one(things, NUMTHINGS))
    {
	case 0:
	    cur->o_type = POTION;
	    cur->o_which = pick_one(pot_info, MAXPOTIONS);
	when 1:
	    cur->o_type = SCROLL;
	    cur->o_which = pick_one(scr_info, MAXSCROLLS);

(wait...what the Hell is a 'when'?)

     #define when		break;case

Oh.  Oh my.  I think I've seen something like this in the Linux kernel sources, but it really grinds my gears when people use preprocessor gimmicks to invent new language keywords.