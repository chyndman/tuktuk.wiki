# Age of Tuk

This page is the user-facing documentation for playing Age of Tuk (AoT), a strategy game among members of a server. Some design choices are also covered.

In Age of Tuk, server members race to acquire Amethysts by irradiating their Tuken Mine with Nuclear Ankhs. Bandits are used to raid other members to capture Ankhs.

## Joining

By default a member is not a participant in the ongoing game. Non-participants can still mine Tukens and use them in non-AoT contexts, and they cannot be raided.

Use the `/aot join` command to enter the current game. Upon joining, your Tuken balance is reset to ₺0 (so that non-participants can't later join a game with an unfair advantage). You also spawn with an initial Bandit army of 3 spearmen and 2 archers, and with one Anhk in your Vault.

