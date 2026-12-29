---
description: >-
  How to get, feed, nickname and sell a pet in Crownicles, with the list of
  all pets by rarity, from common to mythical, and their powers in fights.
---

# Pets

Since version [2.1.2](https://history.crownicles.com/crownicles-v2/2.1.2) of Crownicles, you can have one or more **pets**.

To get information about your pet, use the `/pet` command.

Pets have the same **rarity** levels as equipment (from common to mythical).

Pets have a **mood**: if you feed them regularly, their mood gets better. Conversely, if you neglect them, it goes down.

### How to get a pet?

You can get a pet in the guild's daily reward (`/guilddailybonus`), with a 7% chance as long as the guild shelter is not full, or in small events.

The probability of getting higher rarities increases with your guild's level.

| Guild level / Pet rarity | Common :large\_orange\_diamond: | Uncommon :fire: | Exotic :trident: | Rare :comet: | Special :dizzy: | Epic :star: | Legendary :star2: | Mythical :gem: |
| ------------------------ | ------------------------------- | --------------- | ---------------- | ------------ | --------------- | ----------- | ----------------- | -------------- |
| 0-30                     | 43.76%                          | 25%             | 15%              | 10%          | 5%              | 1%          | 0.23%             | 0.02%          |
| 31-60                    | 0%                              | 44.44%          | 26.67%           | 17.78%       | 8.89%           | 1.78%       | 0.41%             | 0.04%          |
| 61-90                    | 0%                              | 0%              | 48%              | 32%          | 16%             | 3.2%        | 0.74%             | 0.06%          |
| 91-120                   | 0%                              | 0%              | 0%               | 61.54%       | 30.77%          | 6.15%       | 1.42%             | 0.12%          |
| 121-150                  | 0%                              | 0%              | 0%               | 0%           | 80%             | 16%         | 3.68%             | 0.32%          |

{% hint style="info" %}
If you get a pet in a small event, its rarity is drawn with the odds of a level 20 guild.
{% endhint %}

You can free your pet, or a pet from the guild shelter, with the `/petfree` command.

{% hint style="danger" %}
Be careful, this cannot be undone. A pet that has been freed is gone for good.
{% endhint %}

## What is a pet for?

A pet does the following:

* During small events, you interact with your pet. Depending on its mood, it can give you resources (or make you lose some), gain (or lose) love points, or simply do nothing.
* During fights, each pet helps its owner (or at least tries to).
* You can send your pet to explore the world and bring back rewards with expeditions.

You can also caress it (but this has no effect on its mood).

### How to feed and train my pet? <a href="#acheter-de-la-nourriture" id="acheter-de-la-nourriture"></a>

#### Buying food

Pet food is bought in cities, at the guild supply. Your guild must have built its shop, and the food is paid for by the guild treasury. If you don't have a guild, you only have access to the most basic food, the treat :candy:, which you buy for 20 :moneybag: directly with the `/petfeed` command. If you are in the city where your guild domain :european\_castle: is located, you buy the food in the guild shop :shopping\_cart:.

{% hint style="info" %}
Your pet can also find food during your adventure.
{% endhint %}

{% hint style="success" %}
Each fight that you do not lose can strengthen the bond with your pet, if it helped you and is not trained yet.
{% endhint %}

#### Giving food

Food changes your pet's mood. To feed your pet, use the `/petfeed` command.

Each type of food gives your pet a different number of love points:

* Treats give 1 love point.
* Meat and salads give 3 love points.
* Ultimate soups give 5 love points.

However, the type of food has no influence on how long your pet stays full.

{% hint style="info" %}
How long a pet stays full only depends on its species (between 30 minutes and 5 hours).
{% endhint %}

{% hint style="warning" %}
Some pets have a specific diet (herbivore or carnivore) and won't be able to enjoy some types of food. Don't feed salad to your T-Rex!
{% endhint %}

#### Affection levels

Don't neglect your pet! Its mood will go down if you forget to take care of it.

{% hint style="warning" %}
A pet loses one love point per day on average, whatever its rarity.
{% endhint %}

There are 5 mood levels, ranked as follows:

1. :smirk\_cat: Feisty (between 0 and 4 love points)
2. :pouting\_cat: Wild (between 5 and 19 love points)
3. :scream\_cat: Fearful (between 20 and 49 love points)
4. :smiley\_cat: Tamed (between 50 and 99 love points)
5. :heart\_eyes\_cat: Trained (between 100 and 110 love points)

{% hint style="danger" %}
Some actions are not possible with a feisty pet!
{% endhint %}

{% hint style="warning" %}
Selling a pet to another player sets its mood back to :pouting\_cat: Wild.

Changing owners is hard on an animal!
{% endhint %}

For 3 gems, the veterinarian gives you information about the pet that is currently with you, and gives it 15 love points :revolving\_hearts: if it is not tamed or trained yet. You will learn exactly how its mood is doing, when it will be hungry, and much more. The veterinarian can be found in Seawynne and Claire de Ville.

### How to store my pet?

You can store your pet in your **guild shelter**, or take it back with you. To do so, use the `/pettransfer` command. A menu lets you leave your pet in the shelter, swap it for one from the shelter, or cancel the transfer.

To see the shelter, you can use the `/guildshelter` command.

{% hint style="info" %}
Your guild shelter can host up to 6 pets by default, and up to 18 once upgraded.
{% endhint %}

### How to give a nickname to a pet? <a href="#surnommer-un-familier" id="surnommer-un-familier"></a>

You can give your pet a nickname to make it unique. To do so, use the `/petnickname` command while your pet is with you. For example, `/petnickname nickname:Elle` will nickname your pet "Elle".

### How to sell a pet? <a href="#vente-de-familiers" id="vente-de-familiers"></a>

If you want to part with a pet but don't have the heart to free it (or if you just love money), you can sell the pet that is with you. To do so, use the `/petsell` command with the price you want. For example, to put your pet up for sale for 1000 :moneybag:, enter `/petsell price:1000`.

There are some important conditions for selling pets:

* You can't sell a pet to a member of your own guild.
* You must be in a guild to sell a pet, but not to buy one.
* You can't sell a pet for less than 100 :moneybag:, nor for more than 50,000 :moneybag:.
* The buyer must not already have a pet with them.
* A feisty pet can't be sold.

{% hint style="warning" %}
The money goes to the treasury of the seller's guild, minus a 5% fee (350 :moneybag: at most).
{% endhint %}

### Available pets

<table><thead><tr><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th width="151.2000732421875"></th></tr></thead><tbody><tr><td>Common 🔶</td><td>Uncommon 🔥</td><td>Exotic 🔱</td><td>Rare ☄️</td><td>Special 💫</td><td>Epic ⭐</td><td>Legendary 🌟</td><td>Mythical 💎</td></tr><tr><td>Dog <span data-gb-custom-inline data-tag="emoji" data-code="1f415">🐕</span><br>Poodle <span data-gb-custom-inline data-tag="emoji" data-code="1f429">🐩</span><br>Cat <span data-gb-custom-inline data-tag="emoji" data-code="1f408">🐈</span><br>Black cat <span data-gb-custom-inline data-tag="emoji" data-code="1f408-2b1b">🐈‍⬛</span><br>Mouse <span data-gb-custom-inline data-tag="emoji" data-code="1f401">🐁</span><br>Hamster <span data-gb-custom-inline data-tag="emoji" data-code="1f439">🐹</span><br>Rabbit <span data-gb-custom-inline data-tag="emoji" data-code="1f407">🐇</span><br>Cow <span data-gb-custom-inline data-tag="emoji" data-code="1f404">🐄</span><br>Pig <span data-gb-custom-inline data-tag="emoji" data-code="1f416">🐖</span><br>Rooster/Hen <span data-gb-custom-inline data-tag="emoji" data-code="1f414">🐔</span><br>Bird <span data-gb-custom-inline data-tag="emoji" data-code="1f426">🐦</span><br>Duck <span data-gb-custom-inline data-tag="emoji" data-code="1f986">🦆</span><br>Dove <span data-gb-custom-inline data-tag="emoji" data-code="1f54a">🕊️</span><br>Fish <span data-gb-custom-inline data-tag="emoji" data-code="1f41f">🐟</span><br>Snail <span data-gb-custom-inline data-tag="emoji" data-code="1f40c">🐌</span><br>Chick <span data-gb-custom-inline data-tag="emoji" data-code="1f424">🐤</span></td><td>Stallion/Mare <span data-gb-custom-inline data-tag="emoji" data-code="1f40e">🐎</span><br>Ram/Ewe <span data-gb-custom-inline data-tag="emoji" data-code="1f411">🐑</span><br>Goat <span data-gb-custom-inline data-tag="emoji" data-code="1f410">🐐</span><br>Turkey <span data-gb-custom-inline data-tag="emoji" data-code="1f983">🦃</span><br>Fox/Vixen <span data-gb-custom-inline data-tag="emoji" data-code="1f98a">🦊</span><br>Toad/Frog <span data-gb-custom-inline data-tag="emoji" data-code="1f438">🐸</span><br>Owl <span data-gb-custom-inline data-tag="emoji" data-code="1f989">🦉</span><br>Bat <span data-gb-custom-inline data-tag="emoji" data-code="1f987">🦇</span><br>Wild boar/Wild sow <span data-gb-custom-inline data-tag="emoji" data-code="1f417">🐗</span><br>Seal <span data-gb-custom-inline data-tag="emoji" data-code="1f9ad">🦭</span><br>Rat <span data-gb-custom-inline data-tag="emoji" data-code="1f400">🐀</span><br>Goose <span data-gb-custom-inline data-tag="emoji" data-code="1fabf">🪿</span></td><td>Turtle <span data-gb-custom-inline data-tag="emoji" data-code="1f422">🐢</span><br>Snake <span data-gb-custom-inline data-tag="emoji" data-code="1f40d">🐍</span><br>Lizard <span data-gb-custom-inline data-tag="emoji" data-code="1f98e">🦎</span><br>Koala <span data-gb-custom-inline data-tag="emoji" data-code="1f428">🐨</span><br>Penguin <span data-gb-custom-inline data-tag="emoji" data-code="1f427">🐧</span><br>Hippopotamus <span data-gb-custom-inline data-tag="emoji" data-code="1f99b">🦛</span><br>Llama <span data-gb-custom-inline data-tag="emoji" data-code="1f999">🦙</span><br>Swan <span data-gb-custom-inline data-tag="emoji" data-code="1f9a2">🦢</span><br>Flamingo <span data-gb-custom-inline data-tag="emoji" data-code="1f9a9">🦩</span><br>Raccoon <span data-gb-custom-inline data-tag="emoji" data-code="1f99d">🦝</span><br>Skunk <span data-gb-custom-inline data-tag="emoji" data-code="1f9a8">🦨</span><br>Badger <span data-gb-custom-inline data-tag="emoji" data-code="1f9a1">🦡</span><br>Beaver <span data-gb-custom-inline data-tag="emoji" data-code="1f9ab">🦫</span><br>Donkey <span data-gb-custom-inline data-tag="emoji" data-code="1facf">🫏</span></td><td>Bear <span data-gb-custom-inline data-tag="emoji" data-code="1f43b">🐻</span><br>Wolf <span data-gb-custom-inline data-tag="emoji" data-code="1f43a">🐺</span><br>Sloth <span data-gb-custom-inline data-tag="emoji" data-code="1f9a5">🦥</span><br>Chipmunk <span data-gb-custom-inline data-tag="emoji" data-code="1f43f">🐿️</span><br>Hedgehog <span data-gb-custom-inline data-tag="emoji" data-code="1f994">🦔</span><br>Polar bear <span data-gb-custom-inline data-tag="emoji" data-code="1f43b-2744">🐻‍❄️</span><br>Panda <span data-gb-custom-inline data-tag="emoji" data-code="1f43c">🐼</span><br>Scorpion <span data-gb-custom-inline data-tag="emoji" data-code="1f982">🦂</span><br>Crocodile <span data-gb-custom-inline data-tag="emoji" data-code="1f40a">🐊</span><br>Elephant <span data-gb-custom-inline data-tag="emoji" data-code="1f418">🐘</span><br>Zebra <span data-gb-custom-inline data-tag="emoji" data-code="1f993">🦓</span><br>Jellyfish <span data-gb-custom-inline data-tag="emoji" data-code="1fabc">🪼</span><br>Shrimp <span data-gb-custom-inline data-tag="emoji" data-code="1f990">🦐</span><br>Sea urchin <span data-gb-custom-inline data-tag="emoji" data-code="2734">✴️</span><br>Crab <span data-gb-custom-inline data-tag="emoji" data-code="1f980">🦀</span></td><td>Monkey <span data-gb-custom-inline data-tag="emoji" data-code="1f412">🐒</span><br>Rhinoceros <span data-gb-custom-inline data-tag="emoji" data-code="1f98f">🦏</span><br>Dromedary <span data-gb-custom-inline data-tag="emoji" data-code="1f42a">🐪</span><br>Camel <span data-gb-custom-inline data-tag="emoji" data-code="1f42b">🐫</span><br>Giraffe <span data-gb-custom-inline data-tag="emoji" data-code="1f992">🦒</span><br>Kangaroo <span data-gb-custom-inline data-tag="emoji" data-code="1f998">🦘</span><br>Peacock/Peahen <span data-gb-custom-inline data-tag="emoji" data-code="1f99a">🦚</span><br>Parrot <span data-gb-custom-inline data-tag="emoji" data-code="1f99c">🦜</span><br>Otter <span data-gb-custom-inline data-tag="emoji" data-code="1f9a6">🦦</span><br>Tiger/Tigress <span data-gb-custom-inline data-tag="emoji" data-code="1f405">🐅</span><br>Octopus <span data-gb-custom-inline data-tag="emoji" data-code="1f419">🐙</span><br>Whale <span data-gb-custom-inline data-tag="emoji" data-code="1f40b">🐋</span><br>Deer/Doe <span data-gb-custom-inline data-tag="emoji" data-code="1f98c">🦌</span><br>Bison <span data-gb-custom-inline data-tag="emoji" data-code="1f9ac">🦬</span><br>Moose <span data-gb-custom-inline data-tag="emoji" data-code="1face">🫎</span></td><td>Lion/Lioness <span data-gb-custom-inline data-tag="emoji" data-code="1f981">🦁</span><br>Eagle <span data-gb-custom-inline data-tag="emoji" data-code="1f985">🦅</span><br>Dodo <span data-gb-custom-inline data-tag="emoji" data-code="1f9a4">🦤</span><br>Leopard <span data-gb-custom-inline data-tag="emoji" data-code="1f406">🐆</span><br>Mammoth <span data-gb-custom-inline data-tag="emoji" data-code="1f9a3">🦣</span><br>Snowman/Snowwoman <span data-gb-custom-inline data-tag="emoji" data-code="26c4">⛄</span><br>Penguin <span data-gb-custom-inline data-tag="emoji" data-code="1f427">🐧</span><br>Puffer fish <span data-gb-custom-inline data-tag="emoji" data-code="1f421">🐡</span><br>Shark <span data-gb-custom-inline data-tag="emoji" data-code="1f988">🦈</span><br>Lobster <span data-gb-custom-inline data-tag="emoji" data-code="1f99e">🦞</span><br>Dolphin <span data-gb-custom-inline data-tag="emoji" data-code="1f42c">🐬</span><br>Water buffalo <span data-gb-custom-inline data-tag="emoji" data-code="1f403">🐃</span><br>Orangutan <span data-gb-custom-inline data-tag="emoji" data-code="1f9a7">🦧</span><br>Gorilla <span data-gb-custom-inline data-tag="emoji" data-code="1f98d">🦍</span></td><td>Unicorn <span data-gb-custom-inline data-tag="emoji" data-code="1f984">🦄</span><br>Dragon <span data-gb-custom-inline data-tag="emoji" data-code="1f409">🐉</span><br>T-Rex <span data-gb-custom-inline data-tag="emoji" data-code="1f996">🦖</span><br>Stitch/Angel <span data-gb-custom-inline data-tag="emoji" data-code="1f535">🔵</span> / <span data-gb-custom-inline data-tag="emoji" data-code="1f7e3">🟣</span><br>Scarlet duck <span data-gb-custom-inline data-tag="emoji" data-code="1f986">🦆</span><br>Snowman/Snowwoman <span data-gb-custom-inline data-tag="emoji" data-code="2603">☃️</span><br>Alien <span data-gb-custom-inline data-tag="emoji" data-code="1f47d">👽</span><br>Tropical fish <span data-gb-custom-inline data-tag="emoji" data-code="1f420">🐠</span><br>Whale <span data-gb-custom-inline data-tag="emoji" data-code="1f433">🐳</span><br>Phoenix <span data-gb-custom-inline data-tag="emoji" data-code="1f426-1f525">🐦‍🔥</span><br>Diplodocus <span data-gb-custom-inline data-tag="emoji" data-code="1f995">🦕</span><br>Blackbird <span data-gb-custom-inline data-tag="emoji" data-code="1f426-2b1b">🐦‍⬛</span><br>Raven <span data-gb-custom-inline data-tag="emoji" data-code="1f426-2b1b">🐦‍⬛</span><br>Jack-o'-lantern <span data-gb-custom-inline data-tag="emoji" data-code="1f383">🎃</span><br>Ghost <span data-gb-custom-inline data-tag="emoji" data-code="1f47b">👻</span></td><td>Fairy <span data-gb-custom-inline data-tag="emoji" data-code="1f9da">🧚</span><br>Vampire <span data-gb-custom-inline data-tag="emoji" data-code="1f9db">🧛</span></td></tr></tbody></table>

{% hint style="info" %}
There are two versions of the snowman:

* The epic version.
* The legendary version.

You can easily recognise the rarer one: its emoji is surrounded by snowflakes!

There are also two whales in the game:

* The special version, a classic whale.
* The legendary version, which has a jet of water on its back.

Finally, two different species are called "Penguin" in English: an exotic one and an epic one.
{% endhint %}

### Pet powers in fights

{% tabs %}
{% tab title="Common" %}
#### Common pets :large\_orange\_diamond:

🐕 **dog**: lightly bites the opponent

🐩 **poodle**: lightly bites the opponent

🐈 **cat**: lightly scratches the opponent

🐈‍⬛ **black cat**: puts a curse on the opponent

🐭 **mouse**: scares the opponent's elephant

🐹 **hamster**: deals laughable damage to the opponent

🐰 **rabbit**: deals laughable damage to the opponent

🐄 **cow**: charges and stuns the opponent

🐖 **pig**: charges the opponent

🐓 **rooster/hen**: pecks the opponent

🐦 **bird**: pecks the opponent

🦆 **duck**: pecks the opponent

🕊️ **dove**: heals both its owner and the opponent

🐟 **fish**: protects its owner from fire

🐌 **snail**: does absolutely nothing (but does it well)

🐥 **chick**: deals insignificant damage to the opponent
{% endtab %}

{% tab title="Uncommon" %}
#### Uncommon pets :fire:

🐎 **stallion/mare**: boosts its owner's speed

🐏 **ram/ewe**: charges the opponent

🐐 **goat**: charges the opponent

🦃 **turkey**: deals insignificant damage to the opponent

🦊 **fox/vixen**: bites the opponent

🐸 **toad/frog**: poisons the opponent

🦉 **owl**: protects its owner from blindness

🦇 **bat**: attacks the opponent and heals its owner

🐗 **wild boar/wild sow**: charges and stuns the opponent

🦭 **seal**: gives breath back to its owner

🐀 **rat**: bites the opponent, sometimes poisoning them

🪿 **goose**: pecks the opponent
{% endtab %}

{% tab title="Exotic" %}
#### Exotic pets :trident:

🐢 **turtle**: increases its owner's defense, but slows them down

🐍 **snake**: bites and poisons the opponent

🦎 **lizard**: slightly heals its owner

🐨 **koala**: does nothing (and is proud of it)

🐧 **penguin**: slides into the opponent

🦛 **hippopotamus**: savagely attacks the opponent and deals light damage to its owner

🦙 **llama**: spits on the opponent after a physical attack

🦢 **swan**: charges the opponent

🦩 **flamingo**: deals insignificant damage to the opponent

🦝 **raccoon**: steals the opponent's weapon

🦨 **skunk**: poisons the opponent

🦡 **badger**: lightly scratches the opponent

🦫 **beaver**: boosts its owner's defense

🫏 **donkey**: boosts its owner's speed
{% endtab %}

{% tab title="Rare" %}
#### Rare pets :comet:

🐻 **bear**: charges and stuns the opponent

🐺 **wolf**: bites the opponent

🦥 **sloth**: does nothing (and that's already quite a feat)

🐿️ **chipmunk**: deals insignificant damage to the opponent

🦔 **hedgehog**: stings the opponent after a physical attack

🐻‍❄️ **polar bear**: protects its owner from the cold and, once per fight, pounces on an opponent who is catching their breath

🐼 **panda**: does nothing (it simply can't be bothered)

🦂 **scorpion**: bites and poisons the opponent

🐊 **crocodile**: bites the opponent

🐘 **elephant**: gives back the breath its owner used

🦓 **zebra**: boosts its owner's speed

:jellyfish: **jellyfish**: paralyses the opponent

🦐 **shrimp**: does nothing (but its heart is in it)

🦀 **crab**: pinches the opponent

:eight\_pointed\_black\_star: **sea urchin**: stings the opponent after a physical attack
{% endtab %}

{% tab title="Special" %}
#### Special pets :dizzy:

🐒 **monkey**: steals the opponent's weapon

🦏 **rhinoceros**: strikes the opponent with its horn

🐪 **dromedary**: boosts its owner's speed

🐫 **camel**: boosts its owner's speed

🦒 **giraffe**: protects its owner from blindness

🦘 **kangaroo**: punches the opponent

🦚 **peacock/peahen**: pecks the opponent

🦜 **parrot**: pecks the opponent

🦦 **otter**: gives breath back to its owner

🐅 **tiger/tigress**: fiercely claws the opponent

🐙 **octopus**: blinds the opponent

🐋 **whale**: swallows the opponent

🦌 **deer/doe**: strikes the opponent with its antlers

🦬 **bison**: charges and stuns the opponent

🫎 **moose**: takes away the opponent's shield
{% endtab %}

{% tab title="Epic" %}
#### Epic pets :star:

🦁 **lion/lioness**: fiercely claws the opponent

🦅 **eagle**: protects its owner from blindness and, once per fight, dives on an exhausted opponent

🦤 **dodo**: pecks the opponent

🐆 **leopard**: fiercely claws the opponent

🦣 **mammoth**: protects its owner from the cold and gradually strengthens their physical attacks

⛄ **snowman/snowwoman**: freezes the opponent

🐧 **penguin**: slides into the opponent

🐡 **puffer fish**: protects its owner from fire

🦈 **shark**: scares all fish, then bites the opponent once wounded and makes them bleed

🦞 **lobster**: pinches the opponent

🐬 **dolphin**: protects its owner from fire

🐃 **water buffalo**: charges and stuns the opponent

🦧 **orangutan**: randomly boosts its owner's speed, defense or attack

🦍 **gorilla**: punches the opponent
{% endtab %}

{% tab title="Legendary" %}
#### Legendary pets :star2:

🦄 **unicorn**: heals its owner after a magic attack

🐉 **dragon**: burns the opponent

🦖 **T-Rex**: savagely attacks the opponent and deals light damage to its owner

🟣 **Stitch/Angel**: savagely attacks the opponent and deals light damage to its owner

🦆 **scarlet duck**: savagely attacks the opponent halfway through the fight, unless they have less energy than its owner

☃️ **snowman/snowwoman**: freezes the opponent

👽 **alien**: confuses the opponent

🐠 **tropical fish**: protects its owner from fire

🐳 **whale**: swallows the opponent

🐦‍🔥 **phoenix**: heals its owner

🦕 **diplodocus**: crushes the opponent

🐦‍⬛ **blackbird**: pecks the opponent

🐦‍⬛ **raven**: curses the opponent

🎃 **jack-o'-lantern**: its hypnotic gaze petrifies the opponent

👻 **ghost**: puts a curse on the opponent
{% endtab %}

{% tab title="Mythical" %}
#### Mythical pets :gem:

:vampire: **vampire**: heals its owner with the opponent's life force; its bite causes bleeding

:fairy: **fairy**: heals its owner efficiently and regularly
{% endtab %}
{% endtabs %}

### Expeditions

To unlock expeditions, you need the Anchoring Talisman. [Velanna](../notions-avancees/small-events-on-the-main-continent.md#expedition-advice) gives it to you from your third meeting onwards, if you have a pet that is fed and not feisty, you are at least level 30, you belong to a guild, and your pet has already been shown to [Talvar](../notions-avancees/small-events-on-the-main-continent.md#the-animal-loving-dwarf).

Expeditions cost provisions (up to 32 :meat\_on\_bone:) and take time (up to 3 days). In return, a partial or total success brings back tokens :coin:, money :moneybag:, experience :star:, points :medal:, materials :bricks: and a piece of equipment :hammer\_pick:.

{% hint style="info" %}
Remember to check your guild's food storage before sending your pet on an expedition. If it does not have enough provisions, its chances of success are considerably reduced.
{% endhint %}

To start an expedition, you need an Anchoring Talisman and a pet that is fed and has at least 20 love points. Then use the `/pet` command and click on the :map: **Expedition** button: a menu will offer you 3 to 5 destinations.

{% hint style="info" %}
Each expedition has a set duration range: less than 1 hour for the first one, less than 10 hours for the second one, and 12 hours to 3 days for the third one. Each pet has a speed stat, between 1 and 30, which can shorten or lengthen the final duration.
{% endhint %}

{% hint style="info" %}
Some places have 2 biomes: in that case, one expedition is offered for each biome.
{% endhint %}

{% hint style="info" %}
The places of the first two expeditions depend on your position on the map: they are the places you are leaving from and travelling to.
{% endhint %}

{% hint style="warning" %}
If you cancel the departure of an expedition or call your pet back before the end, it will lose a lot of trust in you from the second time in the same week (Monday to Sunday), and more and more each time.
{% endhint %}

Before choosing an expedition, keep in mind that its success rate and rewards depend on many factors. Danger and land increase the risk of failure, while the strength :muscle: and love :revolving\_hearts: of your pet reduce it.

| Danger | Land |
| ------ | ---- |
| <p>-Chill 🌿 (0–10)<br>-Serene ☀️ (11–20)<br>-Random 🌤️ (21–32)<br>-Risky ⚡ (33–45)<br>-Dangerous 🔥 (46–58)<br>-Perilous ⚠️ (59–72)<br>-Deadly 💀 (73–86)<br>-Desperate ⚰️ (87–100)</p> | <p>-Clear 🌸 (0–20)<br>-Accessible 🌲 (21–40)<br>-Rugged ⛰️ (41–60)<br>-Hostile 🏔️ (61–80)<br>-Perilous 🌋 (81–100)</p> |

{% hint style="info" %}
Land has 4 times less impact on failure than danger, but the same influence on the loot.
{% endhint %}

{% hint style="info" %}
The biome of the expedition influences the danger: a grotto is more often perilous and a plain more often calm. It also influences the rewards: some biomes give more experience :star:, others more points :medal: or money :moneybag:.
{% endhint %}

To increase your chances of success, besides looking at the danger and the land, you can:

* Train your pet.
* Choose a pet with a better strength stat.
* Send your pet to a place it particularly likes. This reduces the risk of failure by 5%.
* Check that your guild's food storage has enough provisions.

{% hint style="danger" %}
A disliked expedition of less than 12 hours has an extra 10% risk of failure.
{% endhint %}

{% hint style="info" %}
You can find out what a pet likes with the :health\_worker: veterinarian, or by trying different biomes.
{% endhint %}

Once the expedition is over, you can call your pet back and collect the loot with the button shown by the `/pet` command.

If the expedition fails, the pet loses 3 love points :revolving\_hearts:.

Otherwise, you receive money :moneybag:, experience :star: and points :medal:. The amounts depend on the danger and land of the expedition, the rations used :meat\_on\_bone:, the type of biome, and whether the success is total or partial (rewards halved). Expeditions also bring back tokens :coin:, materials :bricks: and a piece of equipment :hammer\_pick:, whose quantity and rarity depend on how rich the loot is.

<details>

<summary>Rewards table <span data-gb-custom-inline data-tag="emoji" data-code="1f4ca">📊</span></summary>

The table below sums up the base rewards of expeditions, based on the number of rations :meat\_on\_bone: used. You then need to apply the multipliers of each biome :map:, the preferences of your pet, and the possibility of a partial success (rewards halved, including the number of materials, but not the tokens nor the rarity of the equipment). An expedition of 1 hour or more also brings back 1 extra token :coin:, except for tier 0, which always gives 1 :coin:.

Tokens and equipment are not affected by biomes, by the type of success or by preferences.

<table data-search="false"><thead><tr><th width="147.5" align="center">Reward tier</th><th width="119.5" align="right">🍖 Rations</th><th width="109" align="right">💰 Money</th><th width="139" align="right">⭐ Experience</th><th width="108.5" align="right">🏅 Points</th><th width="110.5" align="center">🪙 Tokens</th><th width="128">💫 Equipment rarity</th><th>Number of materials</th></tr></thead><tbody><tr><td align="center">0</td><td align="right">1 🍖</td><td align="right">50 💰</td><td align="right">35 ⭐</td><td align="right">6 🏅</td><td align="center">1 🪙</td><td>max 💫</td><td>0</td></tr><tr><td align="center">1</td><td align="right">3 🍖</td><td align="right">120 💰</td><td align="right">105 ⭐</td><td align="right">20 🏅</td><td align="center">1–2 🪙</td><td>max 💫</td><td>1</td></tr><tr><td align="center">2</td><td align="right">5 🍖</td><td align="right">235 💰</td><td align="right">245 ⭐</td><td align="right">75 🏅</td><td align="center">2–3 🪙</td><td>max ⭐</td><td>2</td></tr><tr><td align="center">3</td><td align="right">6 🍖</td><td align="right">435 💰</td><td align="right">420 ⭐</td><td align="right">145 🏅</td><td align="center">3–4 🪙</td><td>max 🌟</td><td>2</td></tr><tr><td align="center">4</td><td align="right">8 🍖</td><td align="right">710 💰</td><td align="right">665 ⭐</td><td align="right">210 🏅</td><td align="center">4–5 🪙</td><td>Any</td><td>3</td></tr><tr><td align="center">5</td><td align="right">10 🍖</td><td align="right">1,300 💰</td><td align="right">980 ⭐</td><td align="right">340 🏅</td><td align="center">5–6 🪙</td><td>Any</td><td>3</td></tr><tr><td align="center">6</td><td align="right">12 🍖</td><td align="right">2,100 💰</td><td align="right">1,365 ⭐</td><td align="right">420 🏅</td><td align="center">6–7 🪙</td><td>🔥–💎</td><td>4</td></tr><tr><td align="center">7</td><td align="right">15 🍖</td><td align="right">3,200 💰</td><td align="right">1,785 ⭐</td><td align="right">585 🏅</td><td align="center">7–8 🪙</td><td>🔱–💎</td><td>4</td></tr><tr><td align="center">8</td><td align="right">25 🍖</td><td align="right">4,200 💰</td><td align="right">2,100 ⭐</td><td align="right">650 🏅</td><td align="center">8–9 🪙</td><td>☄️–💎</td><td>5</td></tr><tr><td align="center">9</td><td align="right">32 🍖</td><td align="right">5,000 💰</td><td align="right">2,450 ⭐</td><td align="right">710 🏅</td><td align="center">9–10 🪙</td><td>💫–💎</td><td>5</td></tr></tbody></table>

{% hint style="info" %}
Blessings can also increase these rewards: Increased glory for points :medal:, Golden purse for money :moneybag:, and Expedition token for tokens :coin:.
{% endhint %}

</details>

<details>

<summary>Biomes and their rewards <span data-gb-custom-inline data-tag="emoji" data-code="1f5fa">🗺️</span></summary>

The table below lists the money :moneybag:, experience :star: and points :medal: multipliers of each biome, sorted by difficulty. Plains :ear\_of\_rice:, the easiest ones, are balanced between all rewards, while grottos :hole:, which are particularly difficult, favour money :moneybag:.

<table data-search="false"><thead><tr><th width="133">Biome</th><th>Money multiplier</th><th>Experience multiplier</th><th>Points multiplier</th></tr></thead><tbody><tr><td>Plain <span data-gb-custom-inline data-tag="emoji" data-code="1f33e">🌾</span></td><td>1</td><td>1</td><td>1</td></tr><tr><td>Coast <span data-gb-custom-inline data-tag="emoji" data-code="1f30a">🌊</span></td><td>1.2</td><td>0.7</td><td>0.8</td></tr><tr><td>Forest <span data-gb-custom-inline data-tag="emoji" data-code="1f332">🌲</span></td><td>0.8</td><td>1.3</td><td>0.9</td></tr><tr><td>Desert <span data-gb-custom-inline data-tag="emoji" data-code="1f3dc">🏜️</span></td><td>0.6</td><td>0.4</td><td>1.5</td></tr><tr><td>Mountain <span data-gb-custom-inline data-tag="emoji" data-code="26f0">⛰️</span></td><td>1.9</td><td>1</td><td>0.3</td></tr><tr><td>Marshes <span data-gb-custom-inline data-tag="emoji" data-code="1f33f">🌿</span></td><td>0.4</td><td>1</td><td>1.6</td></tr><tr><td>Ruins <span data-gb-custom-inline data-tag="emoji" data-code="1f3db">🏛️</span></td><td>1.7</td><td>1</td><td>0.5</td></tr><tr><td>Grotto <span data-gb-custom-inline data-tag="emoji" data-code="1f573">🕳️</span></td><td>2.2</td><td>0.5</td><td>0.2</td></tr></tbody></table>

Here is the list of the biomes of each place.

* **Plain 🌾:** Rural Path 🛣️, The Cradle 🌺, Crossroads of Fates 🛣️, Main Road 🛣️, Great Axe 🛣️, The Expanse 🌺, Wolves Path 🛣️, Seawynne 🏘️ & Court of Chapel (King's Castle) :homes:
* **Coast 🌊:** Sentinel Beach 🏖️, Mirage Lake 🚣‍♂️, Vacarme River 🏞️, The Dune 🏖️, Crabs' River 🏞️ & Seawynne 🏘️
* **Forest 🌲:** Oldster's Forest 🌳, Daedalus Path 🛣️, Howling Woods 🌳 & Celestrum Forest 🌳
* **Desert 🏜️:** Kings' Valley 🏜️, Coco Village 🛖 & The Dune 🏖️
* **Mountain ⛰️:** Mount Celestrum ⛰️, Climbing Road 🛣️ & Celestrum Forest 🌳
* **Marshes 🌿:** Marshy Road 🛣️, Mirage Lake 🚣‍♂️ & Crabs' River 🏞️
* **Ruins 🏛️:** Daedalus Path 🛣️, Kings' Valley 🏜️, Main Road 🛣️, Ville Forte 🏚️ & Road of Wonders 🛣️
* **Grotto 🕳️:** Boug-Coton 🛖, Ville Forte 🏚️, Mount Celestrum ⛰️, Claire de Ville 🏘️ & Court of Chapel (King's Castle) :homes:

Places with two biomes appear twice.

</details>

A biome your pet likes :green\_heart: gives 100% of the rewards, while a neutral one only gives 80% and a disliked one :broken\_heart: 25%. After a total success, the pet also gains love points :revolving\_hearts:, and even more if it liked the biome of its adventure. After a partial success, it only gains some if it liked the biome.

{% hint style="info" %}
Expeditions that mention a treasure of tokens bring back three times more tokens :coin:!
{% endhint %}

{% hint style="warning" %}
While your pet is on an expedition, it does not count as being with you: it won't assist you during small events, in fights (attack and defense) or on the mysterious islands.
{% endhint %}

{% hint style="success" %}
The tokens earned from expeditions can take you above the limit of 20, but if you already have 20 tokens or more when the expedition ends, you won't receive any.
{% endhint %}

{% hint style="info" %}
During your expeditions, there is a small chance of finding a Cloning Talisman :dna: (some expeditions mention this talisman, which means a x10 multiplier on that chance). This powerful artifact creates a double of your pet that will help you in small events and in fights, in defense only.
{% endhint %}
