---
description: >-
  The Oracle's blessings in Crownicles: how the treasury triggers them, and
  the list of the benefits they grant to every player.
---

# Blessings

When the Oracle’s treasury is full, a blessing is triggered, granting a benefit to all players, whether or not they have contributed. The list is as follows:

* **Amplified rage:** the [rage](mysterious-islands.md#fight-against-a-wild-animal) gained in combat is doubled for all players.
* **Combat loot:** the rewards of fights between players (money and points) are multiplied by 2 (glory excluded).
* **Energy regeneration:** combat energy regenerates twice as fast.
* **Golden purse:** all money gains are increased by 10%.
* **Increased glory:** all score gains are increased by 20%.
* **Pet love:** the love points earned by pets are doubled.
* **Healing potions:** health potions heal twice as much as usual.
* **Expedition token:** pet expeditions bring back a bonus token.
* **Blessed daily mission:** daily mission rewards are doubled (this also applies retroactively if you had already completed your daily mission when the blessing was triggered).

{% hint style="info" %}
When it is triggered, a blessing is given a duration between 8 and 24 hours. The only exception is the blessed daily mission, which ends at midnight at the latest.

Once you have met the oracle, the `/blessing` command shows the active blessing or the progress of the treasury.
{% endhint %}

The treasury follows several rules to adapt to the players' activity:

* After 4 days, the treasury expires. In that case, the amount required for the next one is divided by 2.
* If the treasury is filled in less than 3 days, the amount required goes up; otherwise, it goes down.
* The amount required is always between 500 and 500,000.
* When the amount required goes up, it does so by 10,000 at most compared to the previous treasury.
