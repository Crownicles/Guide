---
description: >-
  Effrayé, affamé, gelé, endormi… La liste des altérations d'état de
  Crownicles, leur temps d'attente et les moyens de se soigner plus vite.
---

# Altérations d'état

L'altération d'état d'un joueur définit sa situation actuelle. Certains statuts empêchent le joueur d'effectuer certaines actions dans le jeu.

### Liste des états

| Symbole               | Nom des différentes altérations | Temps d'attente |
| --------------------- | ------------------------------- | --------------- |
| :smiley:              | Pas d'altération d'état         | **Ø**           |
| :baby:                | Statut de départ                | **Ø**           |
| :scream:              | Effrayé                         | **15min**       |
| :confounded:          | Confus                          | **40min**       |
| :drooling\_face:      | Affamé                          | **50min**       |
| :cold\_face:          | Gelé                            | **1h**          |
| :foot:                | Mal aux pieds                   | **1h50**        |
| :sleeping:            | Endormi                         | **Variable**    |
| :zany\_face:          | Ivre                            | **4h**          |
| :face\_with\_monocle: | Perdu                           | **4h30**        |
| :head\_bandage:       | Blessé                          | **5h**          |
| :nauseated\_face:     | Malade                          | **5h30**        |
| :dizzy\_face:         | Gravement blessé                | **11h**         |
| :lock:                | Enfermé                         | **24h**         |
| :clock2:              | Occupé                          | **Variable**    |
| :skull:               | Mort                            | **Ø**           |

{% hint style="warning" %}
L'altération d'état "Enfermé" est la seule altération d'état qui ne peut être soignée par le joueur. C'est également la seule altération qui ne peut pas être soignée grâce à une récompense de guilde.
{% endhint %}

{% hint style="danger" %}
L'altération d'état "Mort" bloque la quasi-totalité des commandes du bot : utilisez la commande `/revivre` pour reprendre l'aventure.
{% endhint %}

### Soin des altérations d'état

Les altérations d'état se soignent d'elles-mêmes avec le temps (à l'exception de l'altération "Mort").

Il est cependant possible de soigner une altération d'état autrement qu'en attendant.

#### Obtention d'un "soin des altérations d'état"

Il est possible d'acheter un soin des altérations d'état à l'aide d'un bouton, lors de la commande `/rapport`. Cet achat vous coûtera 510 d'argent ou moins en fonction de la durée restante. Il annulera votre altération d'état et avancera votre voyage de 10m vous permettant d'obtenir un nouveau rapport.

{% hint style="info" %}
Le soin d'altération d'état fait également partie des récompenses journalières de guilde, obtenues avec la commande `/bonusjournalierguilde`.
{% endhint %}

{% hint style="warning" %}
Les jetons :coin: sont le seul moyen de soigner vous-même l'altération d'état occupé (une récompense de guilde peut aussi la retirer), il peut vous en falloir jusqu'à 5 pour les plus longues.

L'altération enfermé :unlock: ne peut être soignée que si un autre joueur paye une caution de 3 000 :moneybag: avec la commande `/delivrer`.
{% endhint %}

<figure><picture><source srcset="../.gitbook/assets/SoinAlte_sombre (1).png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/SoinAlte_clair.png" alt="Soin d&#x27;altération d&#x27;état contre de l&#x27;argent"></picture><figcaption><p>Soin d'altération d'état contre un peu d'argent <span data-gb-custom-inline data-tag="emoji" data-code="1f4b0">💰</span></p></figcaption></figure>

#### Moyens divers permettant de faire avancer le temps plus vite

Certains objets et potions permettent de faire avancer le temps plus rapidement pendant un temps donné. Lorsque ces derniers sont utilisés, c'est comme si le temps s'était écoulé, mais seulement pour votre personnage.

Il est aussi possible d'avancer sur votre voyage de 10m en utilisant des jetons :coin:.
