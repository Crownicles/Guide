---
description: >-
  Check the Crownicles leaderboard with the /top score command: its options,
  how to open a specific page and rankings over a given period.
---

# Rank up

## The `/top score` command

The `/top score` command (not to be confused with `/top glory`) can be used to see the leaderboard of the Crownicles players, by points count. It also displays your ranking, and the page at which you are. The players will be displayed 15 by 15, showing their name, their status, their points count, and their level.

<picture><source srcset="../.gitbook/assets/top_dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/top_light.png" alt="An example of the /top score command, showcasing the top 15 as of this screenshot&#x27;s upload"></picture>

{% hint style="info" %}
The arrows let you easily browse the pages of the leaderboard.
{% endhint %}

### `/top score` options

#### Display a specific page of the leaderboard

It is possible to see a specific page of the leaderboard, by typing `/top score page:<page number>`.

{% hint style="warning" %}
In the example above you don't need to write <>. For example, typing `/top score page:215` will display the users who are ranked between the 3211th and the 3225th place.
{% endhint %}

#### Get a specific timing on the leaderboard

Two periods are available for this command: "All time" (the default option when you don't specify the `duration` option), and "This week". The `duration` option will specify the period on which the leaderboard should be displayed.

For example: `/top score duration:🕤 This week.` will show the leaderboard taking account on the points gathered during the week it was launched.

{% hint style="success" %}
The available values are automatically proposed by Discord, thus there's no possible syntax error as you don't need to write the command entirely by hand!
{% endhint %}

The weekly leaderboard is reset every week, in the night from Sunday to Monday. Only the winner of the weekly leaderboard receives a badge:

🎗️ `Person who dominated a weekly ranking`.

More information about badges can be found on the dedicated page.

{% content-ref url="badges.md" %}
[badges.md](badges.md)
{% endcontent-ref %}
