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

A player has a balance of Amethysts which are the primary victory points in AoT. **The first player to obtain a balance of 8 Amethysts wins.**

### Nuclear Anhks

A player has a balance of Nuclear Anhks which are needed to obtain Amethysts.

### Bandits

A player has a standing army of bandits used for attack and defense. Bandits can be purchased with Tukens at any time. There are two Bandit types:

```
Spearman - melee infantry
-------------------------
Price                ₺140
HP                     14
Dmg to Spearmen         1
Dmg to Archers          1
```

```
Archers - ranged infantry
-------------------------
Price                ₺172
HP                     11
Dmg to Spearmen         2
Dmg to Archers          1
```

## Mechanics

### Base

Your Base is an abstract location which houses your resources and encompasses your Tuken Mine as well as a Vault. Nuclear Anhks you possess can either be located in your Vault or in your Tuken Mine.

### Joining

Upon joining, your Tuken balance is reset to ₺0 (so that non-participants can't later join a game with an unfair advantage). You also spawn with an initial Bandit army of 3 spearmen and 2 archers, and with one Nuclear Anhk in your Vault.


