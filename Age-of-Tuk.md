# Age of Tuk

## Introduction

This page is the user-facing documentation for playing Age of Tuk (AoT), a strategy game among members of a server. Some design choices are also covered.

In Age of Tuk, server members race to acquire Amethysts by irradiating their Tuken Mine with Nuclear Ankhs. Bandits are used to raid other members to capture Ankhs.

### Opt-in

By default a member is not a participant in the ongoing game. Non-participants can still mine Tukens and use them in non-AoT contexts, and they cannot be raided. The design goal is for non-participants not to worry about participants ruining their fun with other Tuk-Tuk functionality. Use the `/aot join` command to enter into the current game as a player.

## Resources

### Tukens

A player has a balance of Tukens which are the central currency of the Tuk-Tuk bot. Use `/tuken mine` or other non-AoT means (such as playing Tukkarat) to obtain Tukens.

### Amethysts

A player has a balance of Amethysts which are the primary victory points in AoT. **The first player to obtain a balance of 20 Amethysts wins.** As a matter of design, there is no way for an Amethyst to be lost or stolen from a player, to ensure forward progress in the game.

### Nuclear Anhks

A player has a balance of Nuclear Anhks which are needed to obtain Amethysts through the Irradiation mechanic.

### Bandits

A player has a standing army of bandits used for attack and defense. Bandits can be purchased with Tukens at any time. There are two Bandit types: the Spearman and the Archer.

```
Spearman
-------------------------
Price                ₺140
HP                     14
Dmg to Spearman         1
Dmg to Archer           1
```

```
Archer
-------------------------
Price                ₺172
HP                     11
Dmg to Spearman         2
Dmg to Archer           1
```

## Mechanics

### Cycle

Some commands in AoT don't have immediate effect; these are "priming" commands which prime an action to resolve at the start of a daily cycle. The players decide on a time during the day at which they want to have each cycle start.

To start a new cycle, two players need to use the `/aot cycle` command within 10 minutes of each other. Once the second command is used, all primed commands are resolved and presented as a response to the command for all to see. Then the command goes on cooldown for 18 hours.

### Base

Your Base is an abstract location which houses your resources and encompasses your Tuken Mine and its Reactors. Any bandit units in your army are stationed at your Base.

#### Reactors

At your Tuken Mine are four Reactors, numbered 1 through 4. You can have at most four Ankhs at your base and they are always installed in reactors from low to high. For example, if you have three Ankhs, reactors 1, 2, and 3 each have an Ankh installed, while reactor 4 is empty.

### Joining

Upon joining with `/aot join`, your Tuken balance is reset to ₺1,200 (the mining mean) and your mine is put on cooldown. You spawn with no Amethysts, Ankhs, or bandit units.

### Ankhtion

Nuclear Ankhs enter the game through a chaotic auction system known as Ankhtion (get it?). Only one Ankh is sold per Ankhtion. The first Ankhtion starts when a second player enters the game with `/aot join`. Use the `/ankhtion view` to check the current price and other status. You can then use `/ankhtion buy` to buy at that price, unless you are at maximum Ankh capacity. Both commands are ephemeral (visible only to the player that uses it).

The Ankhtion very roughly follows a Dutch auction system; the price lowers over time but randomly fluctuates on the way down. At the start of the Ankhtion, the initial price is ₺16,000. Over a period of about 36 hours, the price will jump around but trend towards a reserve price of ₺2,000, at which it will stay until purchased.

There is a cooldown after purchasing the Ankh before the next Anhktion starts, equal to 2 hours per Ankh in play.

### Mining

As with non-participants, using `/tuken mine` will normally add a random number of Tukens to your Tuken balance. The number is sampled from a normal distribution with a mean of ₺1,200 and a standard deviation of ₺80. Mining has a cooldown of 4 hours.

#### Irradiation

For each Nuclear Ankh you have in a Reactor, ₺200 of the Tukens you would've normally received from mining are irradiated causing 1 Amethyst to be mined instead. The full ₺200 must be available for the conversion to take place. For example, if mining without irradiation would yield ₺1,000, mining the deposit irradiated with 2 Anhks will instead yield 2 Amethysts and ₺600. If you have 4 Ankhs but the Tuken yield roll is ₺700, mining yields 3 Amethysts and ₺100.

### Raiding

A player (the Attacker) can capture an Ankh when a cycle starts by scheduling a raid on a Reactor of another player (the Defender).

For attacking, use the priming `/bandit raid` command to schedule a raid at the start of the next cycle. You select the number of spearmen and archers to attack with and the Reactor number to target. You can only schedule one raid in a cycle, and only if you have an empty Reactor.

For defending, use the `/bandit guard` command to assign bandits to guard a Reactor. You select the reactor number and the number of spearmen and archers to guard that reactor. You can set any number of bandits on any reactor, but you can't guard an empty reactor.

Of course, the total number of bandits guarding and raiding cannot exceed the number of bandits you have in total. You may leave bandits unassigned. If you have at least one Ankh, unassigned bandits will be assigned to guard reactors at random.

The raid is resolved by simulating a battle of repeated simultaneous turns and ends when one side loses all of their units. If the raid is repelled (the Defender kills all attacking units), nothing else happens. If the raid succeeds (the Attacker kills all defending units and at least one Attacker unit survives), the raiders captures the Ankh in the reactor.

After a successful raid, each survivor rolls one 6-sided die for each Ankh captured. If a 1 is rolled, they die of radiation poisoning. In other words they have a `(5/6)^n` chance of survival if `n` Ankhs are captured.

## Cycle Resolution

The `/aot cycle` command causes a new cycle to start. When the cycle starts, primed commands are resolved as follows:

1. For each player, if there are two or more primed `/bandit raid` commands to attack that player and those command target the same reactor, all of those commands are canceled entirely (the bandits assigned to the raid revert to guarding a random reactor).
2. Each remaining primed `/bandit raid` command is resolved as a battle (defined in Raiding above).
3. All `/bandit guard` assignments are cleared (bandits revert to being unassigned).
