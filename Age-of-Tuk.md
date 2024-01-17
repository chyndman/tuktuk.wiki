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

A player has a balance of Amethysts which are the primary victory points in AoT. **The first player to obtain a balance of 20 Amethysts wins.**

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

Some commands in AoT don't have immediate effect; these are "priming" commands which prime an action to take place at the end of a daily cycle. The server members agree on a range of time during the day (such as 8:00 PM to 10:00 PM in a common time zone) in which any player is allowed to issue the `/aot cycle` command to resolve all primed commands.

### Base

Your Base is an abstract location which houses your resources and encompasses your Tuken Mine. At most one Nuclear Ankh can be stored in your Value; all other Ankhs are station at the Tuken Mine. Any bandit units in your army are stationed at your Base.

### Joining

Upon joining, your Tuken balance is reset to ₺0 (so that non-participants can't later join a game with an unfair advantage). You also spawn with an initial Bandit army of 3 spearmen and 2 archers, and with one Nuclear Anhk in your Vault.

### Mining

As with non-participants, using `/tuken mine` will normally add a random number of Tukens to your Tuken balance. The number is sampled from a normal distribution with a mean of ₺1,024 and a standard deviation of ₺128. Mining has a cooldown of 4 hours.

#### Irradiation

Use the `/tuken irradiate` command to specify the number of Nuclear Anhks to station at your Mine to irradiate the deposit. The command can also be used to recall the Anhks to your vault. In either case, **moving Anhks will put your mine on cooldown**. A maximum of 4 Anhks can be stationed at the Mine.

Once you mine the irradiated deposit, for each stationed Nuclear Anhk, ₺200 of the Tukens you would've normally received from mining are converted to 1 Amethyst. For example, if mining without irradiation would yield ₺1,000, mining the deposit irradiated with 2 Anhks will instead yield 2 Amethysts and ₺600.

After mining, all Nuclear Anhks are recalled to your Vault.

### Raiding

Use the `/bandit raid` command to attack another player's base. The player using the command is the Attacker and the other player is the Defender. The Attacker specifies the number of spearmen and archers to dispatch to the battle. The Defender's entire standing army is dispatched to the battle. The battle is resolved by simulating repeated simultaneous turns and ends when one side loses all of their units.

If the raid is repelled (the Defender kills all attacking units), nothing else happens. If the raid succeeds (the Attacker kills all defending units), the raiders capture all Nuclear Anhks stationed in the Defender's Tuken Mine and they are placed in the Attacker's Vault. 

For each surviving unit in the raiding party, there is a 100% chance they return to Base. This chance is reduced by 20 percentage points for each Nuclear Ankh captured.
