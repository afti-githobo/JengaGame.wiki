Welcome to the JengaGame wiki!

# Basic design

JengaGame is a first-person game where players scale levels comprised of independent physics objects using a grappling gun. Since both the grappling gun and the simple act of moving around apply forces to the objects that the level is composed of, they can move, if not secure, potentially altering the way players have to proceed, entirely collapsing the structure, or simply getting them killed.

## Grappling gun

Point and shoot. The gun does a raycast and then applies equal but opposite forces to the player and the object they hit, bringing them together, until they are in contact. If you hit an object of exactly even mass to yourself, with a clear line of sight, you'd wind up meeting exactly in the middle; since most level elements are heavier than you, this doesn't happen, but you can and will move things, and you need to understand the structure of the level well enough to anticipate the consequences of your actions. (You will frequently fail to anticipate those consequences, of course; this should be very funny.) The behavior of the gun also means that it will just pull lighter objects toward you, which may be something we can work with.

## Goal crystal

The player's object in each stage is to claim a goal crystal, which is typically located somewhere high up. If the goal crystal hits a solid surface at a significant speed (todo: figure out the numbers here) it will shatter, and the level will reset the same as if the player died. (There is probably a big explosion animation to make sure that the player understands what happened.)

## Player death

The player does not have a health system, and JengaGame does not have combat. If a physics object pushes you into a space smaller than your hitbox, you will be crushed and die. You can also die by making contact with a killplane at the bottom of the level, if one exists. Note, however, that as long as you're not crushed, you can survive contact with any physics object, no matter how fast it's moving! This may be useful.

## Player movement

We're probably just using the default UE5 first-person controller for now, to mitigate potential scope creep, but watch this space? The physics stuff may necessitate adjustments.