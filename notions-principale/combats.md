---
description: A guide about the fights.
---

# Fights

Once your character reaches **level 8**, you unlock the ability to **fight**. This guide will show you the basics.

### Before starting

During a fight, you must take the following statistics into account:

* :zap: Energy
* :dagger: Attack points
* :shield: Defense points
* :rocket: Speed points
* 🌬 Breath
* :lungs: Breath regeneration

{% hint style="info" %}
You can find more information about these statistics in the [profile](profile.md) guide.
{% endhint %}

### Fight types

#### Fight against players

A ranked fight can be started using the `/fight` command. You will face an AI opponent with the class and stats of a random player (provided that their defence glory is no more than 400 points above or below your attack glory, and that you have not already finished your best-of-three series against them this season: it stops as soon as one of you has won twice). If no player is available, you will face a King's guard. The energy lost is consumed and, in a fight against a player, the winner gains glory ✨ and the loser loses some.

{% hint style="info" %}
You can only start a fight if you have 80% or more energy.
{% endhint %}

{% hint style="info" icon="gear" %}
Your glory is divided into two parts, the sum of which makes up the glory displayed on your profile:\
-Attack glory: when you fight another player’s AI.\
-Defence glory: when your AI is attacked by another player.
{% endhint %}

{% hint style="success" %}
At the end of each fight, you’ll receive, in addition to glory, money (depending on the result of the fight and, if you win, on your [league](leagues.md)) and points. Each day, you can earn up to 5 times the win reward of your league (3750 :moneybag: in the Royal league) and 105 points, from your first 3 wins.
{% endhint %}

{% hint style="info" %}
The difficulty of the King's guards adapts to your results: it goes up when you beat them and down when you lose. Each guard has its own level, class, equipment (with upgrades and enchantments) and pet. No glory is at stake against them.
{% endhint %}

A friendly fight can be started with the `/friendlyfight` command. You will face the AI of the player of your choice, using the `user` or `rank` option. The level of the fighters is capped at 100. Nothing is at stake in this fight: no glory, no reward and no energy lost.

{% hint style="info" %}
The `/defense` command lets you choose how your AI fights when another player attacks you. Only some classes have several styles.
{% endhint %}

#### Fight against monsters

Check out [mysterious islands](../notions-avancees/mysterious-islands.md).

### Progress of a fight

Fights are turn-based. On each turn, you choose between several attacks that depend on your class:

* **Infantryman**: Simple attack :crossed\_swords:, Piercing attack :sewing\_needle:, Powerful attack :axe:, Charging attack :magnet:, Protection :person\_gesturing\_no:.
* **Tank**: Simple attack :crossed\_swords:, Intense attack :triumph:, Counterattack :boxing\_glove:, Shield attack :shield:, Defense boost :person\_in\_lotus\_position:.
* **Gunner**: Quick attack :dagger:, Sabotage attack :hammer\_pick:, Boomerang attack :boomerang:, Cannon attack :gun:, Intense attack :triumph:.
* **Knight**: Simple attack :crossed\_swords:, Quick attack :dagger:, Heavy attack :person\_lifting\_weights:, Blessing :angel:, Rest :bed:.
* **Paladin**: Simple attack :crossed\_swords:, Ram attack :ram:, Ultimate attack :comet:, Shield attack :shield:, Divine attack :pray:.
* **Veteran**: Quick attack :dagger:, Energetic attack :zap:, Charging attack :magnet:, Piercing attack :sewing\_needle:, Concentration :dart:.
* **Mage**: Poisonous attack :test\_tube:, Fire attack :fire:, Breath-stealing attack :dash:, Cursed attack :smiling\_imp:, Dark attack :eight\_pointed\_black\_star:.

{% hint style="danger" %}
The attacks above stay the same for the equivalent of each class at the other levels. However, the first classes only have 3 or 4 of them.
{% endhint %}

{% hint style="success" %}
The person with more speed gets first turn (or randomized if both fighters have the same speed).
{% endhint %}

### Attack details

The details of the various attacks can be read below.

<figure><img src="../.gitbook/assets/en_5.1.7_fight.png" alt=""><figcaption><p>That's a lot of attacks!</p></figcaption></figure>

{% hint style="warning" %}
This document dates back to version 5.1.7: some values have changed since then. The up-to-date breath costs are shown by the `/classesinfo` command.
{% endhint %}

**Which attacks cannot be countered by the counterattack** 🥊 ?

_For players:_

> 🔥 Fire attack, 😈 Cursed attack, ✴️ Dark attack, ☄️ Ultimate attack, 🙏 Divine attack, 👼 Blessing, 🧪 Poisonous attack, 🎯 Concentration, 🙅 Protection, 🛏️ Rest, 🥊 Counterattack, 🧘‍♂️ Defense boost, 💨 Breath-stealing attack

_For monsters:_

> 💢 Outrage, 🔊 Roar, 🧑‍🤝‍🧑 Ally Summoning, 😶‍🌫️ Stealth, 🌋 Eruption, ♨️ Lava wave, 🛁 Magma bath, 🧑‍🌾 Mud shot attack, 🏺 Burning mud attack, 🌡️ Heat drain, 🌀 Maelström, ⛈️ Flood

### Breath management

Almost every attack needs a certain amount of breath, which is taken from the fighter's breath reserve each time the attack is used. At the beginning of their turn, a fighter recovers some breath, depending on the breath regeneration :lungs: of their class. The breath reserves of each class and the breath cost of each attack can be checked using the `/classesinfo` command.

{% hint style="info" %}
If a player is out of breath and tries to use an attack that needs more breath than they have, the attack only has a small chance of being launched.
{% endhint %}

### Victory conditions

The fight stops as soon as the energy :zap: of one of the fighters drops to 0. The fighter still standing wins.

A fight can also end in a draw, if the 26th turn ends without a winner or if both fighters reach 0 :zap: on the same turn.

Once a fight is over, you’ll have to wait a while before you can recover the energy ⚡ you’ve lost.

{% hint style="danger" %}
If you don't react for more than 2 minutes, the fight is considered over. You automatically lose the fight and, therefore, all your energy.
{% endhint %}

### Fight history

The `/fighthistory` command displays the results of the fights you have fought as both attacker and defender.

<figure><img src="../.gitbook/assets/fighthistory_dark.png" alt=""><figcaption><p>Since your AI can fight for you, it might be worth finding out how your glory has evolved in your absence.</p></figcaption></figure>
