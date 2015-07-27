So at the time of this writing there's not really anything here to begin with. But I figure this page will be for jotting down my thoughts on what exactly it is I'm making here.

##Mission Statement (sorta)
Magic users in everything are tremendously boring. For the grand majority of cases you have the dude doing all the cool magic stuff (the wizard guy on the screen in the silly hat) and you, the guy sitting in his chair spamming the x key (or saying "magic missile" over and over). 

Basically wizards are always framed as these smart, all-knowning sagelike types but so far as I can tell outside of a few exceptions (magicka and ni no kuni come to mind) not much attempts to model the actual casting of magic on the players side. This goes double for tabletop games, which I find very boring on casting side despite not doing anything all that different from the guy sitting across the table hacking slashing and shooting his way through the horde of enemies. 

I think this disconnect is due to not really being able to properly picture what it is I'm even doing as a spellcaster. Sure pressing "x" is at least a bit more of an action on my part but what goes into casting anyway? I figure the easiest way to model casting in a way that has depth within the real world is to make it a programming language. Games like infinifactory (and basically everything by zachtronics) are super-fun anyway. In terms of actually getting proper depth within this system, well, I guess I'll argue that once I get to that point. But for now I think striving towards a better model of magic is probably, hopefully, going to make things more fun in the long run (and at worst is another project I drop).

So there it is, I'm going to REVOLUTIONIZE the way we think about magic (even though I don't have a game to actually use this system in yet, or a way to modularize the concept). That's something I'll have to plot for another time.

## What its gonna be
Essentially the vision for the finished product is something like zachtronics brilliant spacechem. You have an overall "spell" page where you may begin a new spell, with slots allowing for expansion. These slots hold circles of two major types. Spellcircles which amount to holders for more circles, and runes. A spellcircle has something like 4 or so rune slots and a spell page can hold several circles (not sure what the hard limit is yet if there is one) You can link circles to and from one another to make subordinate functions but essentially for now the circles amount to a program, each rune is an instruction, there is a "head" reader (basically like a turing machine) and the head moves around the circle, reading off each rune and moving around as necessary to subordinate circles. The spell happens, and its super cool. There'll be more documentation on each rune and what it does as time goes on (though I do have the basic ones mapped out, I'm not sure how to get more properly complicated behaviour yet).

###end product (for now)
For now I'm aiming for a supercool animated circle gizmo along with a log of what the spell does, as described by the different effects of each rune (possibly effecting each other depending on the combo).
These can be stored in a spellbook and reaccessed later on, named, described, etc.

If I really feel like it I might add an animation system for what the spell is doing too (but probably not)