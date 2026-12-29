---
description: >-
  Les bénédictions de l'oracle dans Crownicles : comment la cagnotte les
  déclenche et la liste des avantages accordés à tous les joueurs.
---

# Bénédictions

Lorsque la cagnotte de l’oracle est remplie, une bénédiction se déclenche et accorde un avantage à tous les joueurs, qu’ils aient contribué ou non. La liste est la suivante :

* **Rage amplifiée** : La [rage](iles-mysterieuses.md#combat-face-a-un-animal-sauvage) gagnée en combat est doublée pour tous les joueurs.
* **Butin de combat :** les récompenses des combats entre joueurs (argent et points) sont multipliées par 2 (hors gloire).
* **Régénération d'énergie** : l'énergie de combat se régénère à un rythme 2 fois plus rapide.
* **Bourse dorée :** Tous les gains d'argent sont augmentés de 10%.
* **Gloire accrue :** Tous les gains de score sont augmentés de 20%.
* **Amour des familiers** : Les points d'amour gagnés par les familiers sont doublés.
* **Potions curatives** : les potions de vie soignent 2 fois plus que d'habitude.
* **Jeton d'expédition :** Les expéditions de familiers rapportent un jeton bonus.
* **Mission quotidienne bénie :** Les récompenses des missions quotidiennes sont doublées (valable rétroactivement si la bénédiction s'active et que votre mission quotidienne est déjà complétée).

{% hint style="info" %}
La bénédiction prend à son activation une durée en heures entre 8h et 24h. Seule exception : la mission quotidienne bénie s'arrête au plus tard à minuit.

Une fois que vous avez rencontré l'oracle, la commande `/benediction` affiche la bénédiction active ou l'avancement de la cagnotte.
{% endhint %}

La cagnotte suit plusieurs règles pour réagir dynamiquement à l'activité des joueurs :

* Au bout de 4 jours, la cagnotte expire. Dans ce cas, le montant de la cagnotte suivante est divisé par 2.
* Si la cagnotte est complétée en moins de 3 jours, le prix augmente, sinon il baisse.
* Le montant de la cagnotte est compris entre 500 et 500 000.
* Si le prix de la cagnotte augmente, ce sera au maximum de 10 000 par rapport à la cagnotte précédente.
