---
description: >-
  The /report command is the core of Crownicles: events, small events,
  choosing a destination and tokens, and everything a report can show you.
tags:
  - outdated-images
---

# Reports

Reports are the core of the game. A report is a short description of what has happened to your character since your last interaction. To ask for one, use the `/report` command.

### Interface :

The `/report` command has 5 different states:

* The player is travelling.
* The player has a [state alteration](alterations-detat.md).
* The player is doing an event.
* The player is doing a mini event.
* The player is in a [city](cities-and-houses.md).

<figure><img src="../.gitbook/assets/image (53).png" alt=""><figcaption><p>Command interface when the player is travelling</p></figcaption></figure>

### Mini events

The player takes about 9 minutes and 45 seconds to travel between 2 mini events.

<figure><img src="../.gitbook/assets/image (56).png" alt=""><figcaption><p>A mini event example</p></figcaption></figure>

A mini event is mostly a short sentence. However, some can give you items, health or even money.

{% hint style="info" %}
Each mini event gives the player some points, and a little less with each new mini event. These points are added to the points earned at the next event.
{% endhint %}

<figure><img src="../.gitbook/assets/image (59).png" alt=""><figcaption><p>Once the mini event is over, it appears on the travelling interface</p></figcaption></figure>

You can see the number of points earned with the mini events and the waiting time before the next one.

### Events

The events are the core of the game, the player just needs to react to a multiple-choice situation with the buttons. Depending on their choice, different outcomes can occur.

<figure><img src="../.gitbook/assets/image (52).png" alt=""><figcaption><p>An event example</p></figcaption></figure>

In the example above, the player can pick one of the suggested choices, or choose to do nothing.

{% hint style="info" %}
The "do nothing" choice is made automatically after 2 minutes without any other choice. You can force it by manually adding the :end: (`:end:`) reaction to the event's message.
{% endhint %}

{% hint style="success" %}
In some events, doing nothing is the best choice ! (In others, it's the worst)
{% endhint %}

Once the player has made up their mind, they can click on a button (or wait 2 minutes), which triggers the outcome.

<figure><img src="../.gitbook/assets/image (54).png" alt=""><figcaption><p>An outcome example</p></figcaption></figure>

### Destination

After an event, the player is led to choose a destination. It is not possible for a player to go back on their steps (unless it is the only possible choice). This is also where you can choose "Enter City", if the player has arrived in one of the 6 cities and villages.

<figure><img src="../.gitbook/assets/image (55).png" alt=""><figcaption><p>Example of a destination choice</p></figcaption></figure>

The time indicated in parenthesis is the travel time to reach the location, a question mark means that the time is unknown.

<figure><img src="../.gitbook/assets/image (61).png" alt=""><figcaption><p>Here is your information about your destination.</p></figcaption></figure>

### Tokens :coin:

Tokens are an essential resource for your adventure and your travels:

* They are the only way to cure the **busy** state alteration yourself (and they also advance time by 10 minutes).
* They let you move forward 10 minutes on your journey, up to the next mini event or event.

{% hint style="success" %}
You get 3 of them for free every day and can hold up to 20 (some rewards, such as those from expeditions, can go over this limit). If you don't have enough to move forward, a merchant offers to sell you some for 375 :moneybag: each, up to 10 per day and 30 per week.
{% endhint %}
