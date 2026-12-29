---
description: >-
  Show, equip and manage the items in your Crownicles inventory: how it is
  organized and which commands let you interact with your items.
tags:
  - outdated-images
---

# Managing inventory

The inventory is where all the items you find in reports or buy in shops are stored. To see what is in your inventory, use the `/inventory` command.

{% hint style="info" %}
You can check out someone else's inventory as well! Use the `user` or `rank` options of that command to do so. For example, `/inventory rank:42` will showcase the inventory of the user who's ranked 42nd.
{% endhint %}

### Organization of the inventory

![This is someone else's inventory, for example.](<../.gitbook/assets/Capture d’écran 2023-05-06 à 17.16.07.png>)

The inventory is organized in two distinct parts: one that showcases the equipped items, and the other which displays what the player has kept for future use.

The first part of the inventory is divided as follows:

* The weapon slot
* The armor or shield slot
* The potion slot
* The active item slot
* The artifacts slot

The second part, the stock, **keeps additional equipment** that you can switch with your currently equipped items depending on your needs.

Buttons also let you view your materials, your seed and the plants you are carrying.

<figure><img src="../.gitbook/assets/Capture d’écran 2023-05-06 à 17.16.20.png" alt=""><figcaption><p>An example of a player's stock</p></figcaption></figure>

{% hint style="info" %}
You can expand your stock at the tanner's shop in Seawynne. The following additional slots are available to buy:

* 1 weapon slot
* 1 armor slot
* 3 potion slots
* 3 item slots

A [house](../notions-principale/cities-and-houses.md#upgrade-levels) of level 3 or higher also adds slots.
{% endhint %}

{% hint style="warning" %}
Each time you buy an additional slot, the price of the next one at the tanner's shop increases.
{% endhint %}

### Interacting with the inventory's items

The `/dailybonus` command allows you to use an item with a daily effect, with a minimum of 22 hours between each use.

The `/drink` command lets you drink a potion from your inventory. Fight potions cannot be drunk this way.

The `/sell` command lets you sell any equipment from your stock (except potions, which earn nothing and are simply thrown away).

The `/equip` command can be used to switch an active item with a stored one.
