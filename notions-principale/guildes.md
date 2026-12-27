---
description: A guide about guilds.
---

# Guilds

A guild brings together up to 6 players. It gives daily rewards that get better as the guild levels up (above level 100 the rewards barely change, but the last levels let you upgrade some buildings of the guild domain). The maximum level of a guild is 150.

### How do you create a guild ?

You can create a guild with the `/guildcreate` command. It costs 5,000 :moneybag:.

You can also add a description to your guild by using `/guilddescription`.

{% hint style="warning" %}
The name of a guild is unique and must follow some rules:

* Contain at least one letter
* Not contain several spaces in a row
* Not contain special characters (except common accented letters and simple punctuation)
* Be between 2 and 15 characters long
* Not be already taken
{% endhint %}

{% hint style="danger" %}
It is impossible to rename a guild. So be sure to give your guild the right name before confirming the command!
{% endhint %}

### How do you join a guild ?

Every player who has reached level 10 can join a guild. Only the guild leader and the elder can invite players, with the `/guildinvite` command.

{% hint style="info" %}
A channel for recruitment announcements is available on the bot's official server.
{% endhint %}

### View the guild's information

The `/guild` command displays your guild: its name, its level, its experience bar and its members, including those who are on the [boat](../notions-avancees/small-events-on-the-main-continent.md) :ferry:, on a [mysterious island](../notions-avancees/mysterious-islands.md) :island: or inactive :ghost:.

There are also three options available when using this command:

* `guild` Lets you see a guild's information using its name.
* `user` Lets you see a guild's information using one of its members.
* `rank` Lets you see a guild's information using the rank of one of its members.

### Leveling up the guild

Each guild has an experience bar :star:. The steps are the same as those of the players, except that the guild level is capped at 150. Every member can help the guild level up.

#### With small events

In [this small event](../notions-avancees/small-events-on-the-main-continent.md#guild-xp-gained), you can earn guild experience.

#### By upgrading the guild buildings

Each time a guild building is upgraded, the guild gains experience :star:. The more expensive the upgrade, the bigger the reward: 20% of the price is converted into experience, and every 1,000 :moneybag: converted gives between 50 and 450 :star:.

#### By defeating monsters

When exploring the :island: [mysterious islands](../notions-avancees/mysterious-islands.md), the members of a guild earn it experience :star: for each monster they defeat.

#### With daily rewards

Every 22 hours, you can use the `/guilddailybonus` command to get a reward, such as guild experience or money. The type of reward depends on the level of your guild. The guild also receives a few guild points :mirror\_ball:, and the same amount is added to its treasury.

{% hint style="info" %}
The values in the table below are the chances, in percent, of getting each reward depending on the level of the guild.
{% endhint %}

| Guild level | Some money | Guild XP | Personal XP | Status effect cure | Some health | Full health | Time skip | Powerful guild badge | Very powerful guild badge | 5 treats for pets |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0-9                 | 35              | 15                   | 0                      | 20                          | 5           | 0                             | 0                   | 0                      | 0                            | 25                              |
| 10-19               | 35              | 15                   | 1                      | 19                          | 5           | 0.2                           | 1                   | 0                      | 0                            | 23.8                            |
| 20-29               | 35              | 15                   | 2                      | 18                          | 5           | 0.3                           | 2                   | 0                      | 0                            | 22.7                            |
| 30-39               | 35              | 15                   | 4                      | 17                          | 5           | 0.4                           | 3                   | 0                      | 0                            | 20.6                            |
| 40-49               | 35              | 15                   | 6                      | 16                          | 5           | 0.5                           | 4                   | 0                      | 0                            | 18.5                            |
| 50-59               | 35              | 15                   | 8                      | 15                          | 5           | 0.6                           | 5                   | 1                      | 0                            | 15.4                            |
| 60-69               | 35              | 15                   | 10                     | 14                          | 5           | 0.7                           | 6                   | 1                      | 0                            | 13.3                            |
| 70-79               | 35              | 15                   | 15                     | 13                          | 5           | 0.8                           | 7                   | 1                      | 0                            | 8.2                             |
| 80-89               | 35              | 15                   | 20                     | 12                          | 5           | 0.9                           | 8                   | 1                      | 0                            | 3.1                             |
| 90-99               | 35              | 15                   | 20                     | 10                          | 5           | 1                             | 10                  | 1                      | 0                            | 3                               |
| 100-149             | 35              | 15                   | 20                     | 10                          | 5           | 1                             | 10                  | 1                      | 1                            | 2                               |
| 150                 | 40              | 0                    | 30                     | 10                          | 5           | 1                             | 10                  | 1                      | 1                            | 2                               |

{% hint style="danger" %}
The very powerful guild badge :mirror\_ball: does not only depend on the level of the guild but also on its rank. For more details, see [Badges](../notions-avancees/badges.md) or [Mysterious islands](../notions-avancees/mysterious-islands.md).
{% endhint %}

{% hint style="info" %}
You also have a small chance to find a [pet](pets.md) on top of the reward.
{% endhint %}

### How do you set an elder ?

You can choose an elder for your guild with the `/guildelder` command. The elder can then recruit players and change the description of the guild. And of course, if they get on your nerves, you can remove them with `/guildelderremove`.

### What is the guild domain ?

The guild domain is a group of buildings that the guild leader can set up in a city and upgrade, in order to offer better services to the members.\
First, the guild leader has to set up the domain in a city, thanks to the :office\_worker: notary. This is free. The leader can then upgrade the various buildings. The cost is taken directly from the guild's shared treasury.

<details>

<summary><span data-gb-custom-inline data-tag="emoji" data-code="1f6d2">🛒</span> The shop</summary>

The shop costs 2,000 :moneybag:. It allows the members to contribute to the shared treasury and to buy food for the guild.

Treats :candy: cost 20 :moneybag:, meats :meat\_on\_bone: and salads :leafy\_green: cost 250 :moneybag:, and ultimate soups :stew: go up to 600 :moneybag:. Once the shop is built, you can refill the stocks in any city.

For each donation to the treasury, the steward takes a 5% commission, up to 350 :moneybag:.

{% hint style="info" %}
When you buy food, the steward offers you to pay back the amount used, without any commission.
{% endhint %}

</details>

<details>

<summary><span data-gb-custom-inline data-tag="emoji" data-code="1f43e">🐾</span> The shelter</summary>

This building shows the pets of the guild. You can also see them with the `/guildshelter` command. It can hold 6 pets at first.

Each upgrade adds 2 slots, up to 18 slots at level 6, for a price and a minimum guild level. Reaching the maximum level costs 430,000 :moneybag: in total.

<table><thead><tr><th width="97">Level</th><th width="140.5">Cost</th><th width="152.5">Required guild level</th><th>Available slots</th></tr></thead><tbody><tr><td>1</td><td>10,000 <span data-gb-custom-inline data-tag="emoji" data-code="1f4b0">💰</span> </td><td>15</td><td>8</td></tr><tr><td>2</td><td>20,000 <span data-gb-custom-inline data-tag="emoji" data-code="1f4b0">💰</span> </td><td>40</td><td>10</td></tr><tr><td>3</td><td>40,000 <span data-gb-custom-inline data-tag="emoji" data-code="1f4b0">💰</span> </td><td>75</td><td>12</td></tr><tr><td>4</td><td>80,000 <span data-gb-custom-inline data-tag="emoji" data-code="1f4b0">💰</span> </td><td>100</td><td>14</td></tr><tr><td>5</td><td>120,000 <span data-gb-custom-inline data-tag="emoji" data-code="1f4b0">💰</span> </td><td>120</td><td>16</td></tr><tr><td>6</td><td>160,000 <span data-gb-custom-inline data-tag="emoji" data-code="1f4b0">💰</span> </td><td>150</td><td>18</td></tr></tbody></table>

</details>

<details>

<summary><span data-gb-custom-inline data-tag="emoji" data-code="1f356">🍖</span> The warehouse</summary>

This building shows the food stored by the guild. You can also see it with the `/guildstorage` command.

At first, the guild can store 150 :candy:, 90 :meat\_on\_bone: & :leafy\_green: and 30 :stew:. Each level increases the storage and produces some food (the free and automatic daily supplies are shown in brackets in the table below).

<table><thead><tr><th width="97">Level</th><th width="110">Cost</th><th width="136.5">Required guild level</th><th width="116">Treats</th><th width="111">Meats &#x26; salads</th><th width="98">Ultimate soups</th></tr></thead><tbody><tr><td>1</td><td>40,000 <span data-gb-custom-inline data-tag="emoji" data-code="1f4b0">💰</span> </td><td>15</td><td>250 (+3)</td><td>150</td><td>50</td></tr><tr><td>2</td><td>60,000 <span data-gb-custom-inline data-tag="emoji" data-code="1f4b0">💰</span> </td><td>40</td><td>400 (+4)</td><td>240 </td><td>80 </td></tr><tr><td>3</td><td>100,000 <span data-gb-custom-inline data-tag="emoji" data-code="1f4b0">💰</span> </td><td>75</td><td>700 (+5)</td><td>420 (+1)</td><td>140</td></tr><tr><td>4</td><td>120,000 <span data-gb-custom-inline data-tag="emoji" data-code="1f4b0">💰</span> </td><td>100</td><td>1000 (+6)</td><td>600 (+2)</td><td>200 (+1)</td></tr></tbody></table>

</details>

<details>

<summary><span data-gb-custom-inline data-tag="emoji" data-code="2694">⚔️</span> The menagerie</summary>

This building trains the pets of the shelter, so that they automatically gain love points :two\_hearts: every day.

<table><thead><tr><th width="110">Level</th><th width="149.5">Cost</th><th width="142">Required guild level</th><th width="284">Daily love gain</th></tr></thead><tbody><tr><td>1</td><td>150,000 <span data-gb-custom-inline data-tag="emoji" data-code="1f4b0">💰</span> </td><td>50</td><td>+1 <span data-gb-custom-inline data-tag="emoji" data-code="1f495">💕</span> per day</td></tr><tr><td>2</td><td>300,000 <span data-gb-custom-inline data-tag="emoji" data-code="1f4b0">💰</span> </td><td>100</td><td>+2 <span data-gb-custom-inline data-tag="emoji" data-code="1f495">💕</span> per day</td></tr><tr><td>3</td><td>600,000 <span data-gb-custom-inline data-tag="emoji" data-code="1f4b0">💰</span> </td><td>150</td><td>+3 <span data-gb-custom-inline data-tag="emoji" data-code="1f495">💕</span> per day</td></tr></tbody></table>

</details>

{% hint style="info" %}
The guild domain can be moved to another city for 100,000 :moneybag:.
{% endhint %}

### How do you contribute to the treasury ?

There are 4 ways to increase the shared treasury of a guild:

* Give money through the shop, by going to the guild domain.
* Get daily rewards with `/guilddailybonus`.
* Earn guild points :mirror\_ball:, especially on the :island: mysterious islands. Each point earned also adds 1 :moneybag: to the treasury.
* Sell a pet to a player outside the guild with `/petsell`: the money goes to the seller's guild, minus the 5% commission (350 :moneybag: at most).

{% hint style="info" %}
When it is created, the guild starts with a treasury equal to its creation cost: 5,000 :moneybag:.
{% endhint %}

{% hint style="info" %}
Losing guild points :mirror\_ball: does not reduce the treasury.
{% endhint %}

### How do you leave a guild ?

You can leave your guild at any moment by using the `/guildleave` command.\
The guild leader can also use the `/guildkick` command to kick a member.

{% hint style="info" %}
If a guild leader leaves the guild, the elder becomes the new leader. If there is no elder, the guild is disbanded.
{% endhint %}
