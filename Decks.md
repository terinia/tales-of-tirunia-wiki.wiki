# Decks

## What are decks?

Besides the core mechanics, the game offers "decks". Each deck brings a unique playstyle into the game, keeping the gameplay fresh, exciting and deep.

Decks are modelled after locations within Ethoas. When designing a deck, it's important that we keep the aesthetics in line with abilities and extra mechanics that each deck brings into the game.

## Current decks

### Wild Terins

<p align="center">
<img src="https://tirunia.com/assets/images/card-front-wild-terins.png" alt="drawing" width="200"/>
</p>


Probably the simplest deck in the game. It's best suited for beginners who want to understand the fundamental mechanics of the game.

#### Abilities

| Name | Trigger | Description | Tier |
|-------|---------|-------------|------|
| Rage | After Attack | After successfully capturing a card, gain **Enrage** side and perform a capture attempt in each direction. | Legendary |
| Berserk | After Area Captured | When an enemy captures an allied card, apply **Enrage** to each allied card around this card (including diagonally). | Epic |
| Counter Attack | After Placement | When an enemy card is placed next to this card, perform an attack in each direction. | Epic |

#### Status Effects

| Name |  Description |
|-------|-------------|
| Enraged| Gain +1 on each side |

#### Cell Effects

None.

### Radiants

<p align="center">
<img src="https://tirunia.com/assets/images/card-front-radiants.png" alt="drawing" width="250"/>
</p>

This deck revolves around an early placement of its legendary card, the **Hatchling**. The Hatchling is guaranteed to be in the hand of the player every game from round 1. This playstyle is a bit swingy and really relies on good early positioning and scaling into the late game.

#### Abilities 

| Name | Trigger | Description | Tier |
|-------|---------|-------------|------|
| Soul Siphon | After Area Captured | Applies **Hatching** to self. After any area that has a unit is captured, gain a **Feasted** stack. After gaining 5 **Feasted** stacks, transform into Larvae. | Legendary |
| Engorge | After Area Captured | After any area that has a unit is captured, gain a **Engorged** stack. After gaining 5 **Engorged** stacks, transform into Reaper. | Legendary |
| Reap | After Attack | The first time the Reaper spawns and performs an attack, it returns to its owner's hand, then applies **Returned** to the Reaper | Legendary |
| Protect | After Placement | When a card is placed next to this card, apply **Protect** to all nearby allied cards. | Epic |
| Aloof| After Placement | When this card is placed into an empty cell without any nearby enemies, apply **Hidden** to it. If the card is **Hidden**, when an enemy card is placed near this card, perform an attack, then apply **Revealed** to this card. | Epic |

#### Status Effects

| Name |  Description |
|-------|-------------|
| Feasted | Marker for stacks on the card |
| Engorged | Marker for stacks on the card |
| Returned | Marker for the Reaper so that it does not return to its owner's hand after every attack |
| Hidden | The values and image of this card is hidden from the enemy |
| Revealed | Marks that the card was revealed |
| Protect | Gain +1 on all sides |

#### Cell Effects

None

### Bog Fiends

<p align="center">
<img src="https://tirunia.com/assets/images/card-front-bog-fiends.png" alt="drawing" width="250"/>
</p>

The core mechanic of this deck revolves around a status effect called **Decayed** and an ability called **Blight**. Most abilities apply this **Decayed** on enemy cards. **Rotting** cards (those affected by **Blight**) are force captured once 3 **Decayed** stacks are applied on the card.


#### Abilities 

| Name | Trigger | Description | Tier |
|-------|---------|-------------|------|
| Blight | Prepare Effects | Applies **Murkbound** to self. Applies **Unrelenting** to self. | Legendary |
| Blight | After Placement | When this card is placed, apply **Rotting** to each nearby enemy card | Legendary |
| Acidic Aftershock | After Area Defended | When this card's attack is defended, apply **AcidicAftershockEffect** and **Decayed** to the defender. | Epic |
| Venom | After Attack | After this card attacks, apply Decayed to a random nearby enemy unit. | Rare and Epic |

#### Status Effects

| Name |  Trigger | Description |
|-------|---------|-------------|
| Rotting | On New Turn | Apply a **Decayed** stack on the affected card. When there are at least 3 Decayed stacks on this card, force capture it, then remove ALL negative effects from the card and apply **Cured** to it. |
| Decayed | | -1 on each side |
| Murkboud | | This card cannot attack |
| Unrelenting | | This card cannot be captured |
| AcidicAftershockEffect | | Marker for visual effect in client |
| Swamp Surge | | +1 on each side |
| Swamp Decay | | Marker for visual effect. Applies **Decayed** on the affected card |
| Cured | | Cured units cannot be affected by Rotting again. |

#### Cell Effects

| Name |  Trigger | Description |
|-------|---------|-------------|
| Acidic Pools | On Game Start | Create 2 **Acid Pool** on random unoccupied areas. |
| Acidic Pools | On New Turn | Create an **Acid Pool** on a random unoccupied area. |
| Acid Pool | After Placement | When a Bog Fiend card is placed on this area, apply **Swamp Surge** to the card. When any other card is placed on this area, apply **Swamp Decay** instead. |
