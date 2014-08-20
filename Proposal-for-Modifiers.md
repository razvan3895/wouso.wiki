This is a proposal regardind modifiers in wouso. Modifiers are items that modify game mechanics in our way or the other by affecting players. We call the consequences of using modifiers on players "effect". A modifier has a given effect on one or more players.

Different types of modifiers should be implemented in the wouso engine and then enabled in the configuration of an instance. A new type of modifier may be added to the game by implementing it and the enabling it through the Control Panel.

We call modifier a category of ways to modify game mechanics (e.g. spells, artifacts, skills, achivements) and we call item an instance of a modifier (e.g. **a** specific spell, **a** specific artifact, **a** specific skill). Note that item may not be a "physical" object; for example a skill is a player ability, not something he holds. But we will use the term item for simplicity.

## Implementing Modifiers

There should be a Modifier top-level class/model that would be inherited by other modifiers. This class should set the generic attributes and methods used by each modifiers.

The modifier name is the name of the class.

Attributes would be:
  * name: a unique name/identifier for the item that would be present to the user
  * description: a description of the item: what it does, maybe some history/storyline
  * icon: an image/graphical representation of the item
  * type: a type for the item (for example, if something a player would wear items their type be: armor, ring, amulet, helmet, gloves, boots etc.)
  * available: item is available for use
  * list of constrains: what constrains should be satisfied in order for the player to use the item (price, level requirement, game history)
  * list of effects (most of the time there would be a single one): what effects does the item have on the player it is cast upon (the current player or another)

Methods would be:
  * give_to_player: give item to player, player now "holds" the item
  * remove_from_player: remove item from player, player no longer "holds" the item
  * cast: item should do to its action is and cause effects
  * uncast: when item expires or is removed, no action is possible and effects are removed

## Basic Modifier Types

Depending on the game "master", multiple types of modifiers may be implemented. The basic modifier types in the game are: artifacts, spells, skills, badges, achievements. Some ideas on each are shown below.

1. Artifacts

    Artifacts are items of great power that are worn by a player. They are usually given to the player by the game as a reward or they may be bought.

    The moment the artifact is given to a player it is immediately active, its effect is enabled. If the artifact is removed from a player its effect perishes. In other words, from an implementation point of view when give_to_player method is called, the cast method is also called; likewise, when remove_from_player is called, the uncast method is also called.

2. Spell scrolls

    A spell scroll is an item that may be used by a player cast positive effects on himself or an ally, or to cast negative effects on an enemy for a limited ammount of time. Spell scrolls are usually bought.

    The cast action is called by the player holding the spell scroll. The uncast action does nothing.

    A spell scroll item possesses an additional attribute, duration: the duration of the effect of the spell.

3. Skills

    Skills are player abilities; they are not items and cannot be removed from the player. A skill has no price and is gained when a player gets to a new level. Whenever a skills get to a player its effects are instantaneous.

4. Badges

    A badge is a reward for doing a specific action: running a quest, buying a spell. It signals the player has at least once done the specific action. The badge has no effect on a player other then being displayed in her player profile. Badges may be considered to be removable in case the player does something unworthy.

5. Achievements

    Achivements are a recognition of a rather spectacular action such as winning a streak of 5 challenges, completing the quest in less than quarter of a time or others. Similar to a badge an achievement has no effect on a player than being displayed in her player profile. Achivements are part of that player's history and may not be removed.

## Effects

Effects are the updates to a player's stats or game behavior, caused by modifiers. For example an artifact worn by a player could have the effect of allowing him to get 50% bonus when answring a question of day; or a spell cast on player could have the effect of disabling him the ability to run challenges; or a skill of a player may allow her to get an extra question when running a challenge.

Effects are described by formulas, dubbed "Effects Formulas". These formulas are basically implemented in game, and the privileged user may customize some terms in the formulas (e.g. provide $perc bonus, and costumize $perc to be either 25% or 50%).

Effects are enabled and customized in game and then attached to a modifier item. A modifier item may use multiple effects, though it would mostly be a single one, to keep things simple.

## Constrains

Contrains are requirements that a player should satisfy in order to get an item. Such constrains may be the item cost, level requirement, actions in player history, the presence of items in player profile.

Constrains may also be implemented in a formula fashion, similar to effects.

Constrains are implemented and then customized to the priviliged user to be attached to a given item.

## Triggers

Triggers are actions that take place when a certain condition is met. There may be player triggers (when a player completes a quest in a given time, when a player reaches a certain level), or game triggers (when a quest ends, when a certain day in a game is reached). A trigger is made of two components: a condition and an action. Triggers are the basis for gaining skills and achivements, though they may be used for other items as well.