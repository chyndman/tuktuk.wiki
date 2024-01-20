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

To start a new cycle, two players need to use the `/aot cycle` command within 2 minutes of each other. Once the second command is used, all primed commands are resolved and presented as a response to the command for all to see. Then the command goes on cooldown for 18 hours.

### Base

Your Base is an abstract location which houses your resources and encompasses your Tuken Mine. All Nuclear Ankhs you have are stationed at the Tuken Mine. You cannot possess more than 4 Ankhs. Any bandit units in your army are stationed at your Base.

### Joining

Upon joining with `/aot join`, your Tuken balance is reset to ₺0 (so that non-participants can't later join a game with an unfair advantage). Your balances for Nuclear Anhks and Amethysts are also reset, and you spawn with an initial Bandit army of 3 spearmen and 2 archers. You cannot use this command if you have any bandits.

### Ankhtion

Nuclear Ankhs enter the game through a chaotic auction system known as Ankhtion (get it?). Only one Ankh is sold per Ankhtion. The first Ankhtion starts when a second player enters the game with `/aot join`. Use the `/ankhtion view` to check the current price and other status. You can then use `/ankhtion buy` to buy at that price, unless you are at maximum Ankh capacity. Both commands are ephemeral (visible only to the player that uses it).

The Ankhtion very roughly follows a Dutch auction system; the price lowers over time but randomly fluctuates on the way down. At the start of the Ankhtion, the initial price is ₺16,000. Over a period of about 36 hours, the price will jump around but trend towards a reserve price of ₺2,000, at which it will stay until purchased.

There is a cooldown after purchasing the Ankh before the next Anhktion starts, equal to 2 hours per Ankh in play.

### Mining

As with non-participants, using `/tuken mine` will normally add a random number of Tukens to your Tuken balance. The number is sampled from a normal distribution with a mean of ₺1,200 and a standard deviation of ₺80. Mining has a cooldown of 4 hours.

#### Irradiation

For each Nuclear Ankh stationed at your Tuken Mine, ₺200 of the Tukens you would've normally received from mining are converted to 1 Amethyst. For example, if mining without irradiation would yield ₺1,000, mining the deposit irradiated with 2 Anhks will instead yield 2 Amethysts and ₺600.

If you roll a Tuken amount under the total needed for conversion, each conversion has a chance of failing based on the shortfall. For example, a roll of ₺700 while you have 4 Ankhs which requires ₺800 will net no Tukens and each conversion will have a 12.5% chance of failing.

### Raiding

Use the priming `/bandit raid` command to schedule an attack another player's base at the start of the next cycle. The player using the command is the Attacker and the other player is the Defender. A player can only schedule one attack per cycle.

The Attacker specifies the number of spearmen and archers to dispatch to the battle. Any unit at the Defender's base (which aren't staged for an attack of their own) is dispatched to the battle. The battle is resolved by simulating repeated simultaneous turns and ends when one side loses all of their units.

If the raid is repelled (the Defender kills all attacking units), nothing else happens. If the raid succeeds (the Attacker kills all defending units and at least one Attacker unit survives), the raiders capture all Nuclear Anhks stationed in the Defender's Tuken Mine and station them in their own Mine.

For each surviving unit in the raiding party, there is a 100% chance they return to Base. This chance is reduced by 20 percentage points for each Nuclear Ankh captured.

## Cycle Resolution

The `/aot cycle` command causes a new cycle to start. When the cycle starts, primed commands (currently just `/bandit raid` are resolved as follows:

1. For each player, if there are two or more primed `/bandit raid` commands to attack that player, all of those commands are canceled entirely (the bandits assigned to the raid revert to defending their base).
2. Each remaining primed `/bandit raid` command is resolved as a battle (defined in Raiding above).

### Irradiation with newly captured Ankhs

If a player's mine is on cooldown when a new cycle starts, and that player also captures Nuclear Anhks in a raid, a percentage chance of failure to irradiate Tukens into Amethysts proportional to the remaining cooldown is applied to those Anhks for the next of `/tuken mine`. For example, if an Ankh is captured exactly one hour after mining, there are 3 hours out of 4 left in the mining cooldown so that Ankh has a 75% chance of failing to irradiate.