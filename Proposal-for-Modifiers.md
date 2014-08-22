This is a proposal regarding modifiers in wouso. Modifiers are items that modify game mechanics in our way or the other by affecting players. We call the consequences of using modifiers on players "effect". A modifier has a given effect on one or more players.

Different types of modifiers should be implemented in the wouso engine and then enabled in the configuration of an instance. A new type of modifier may be added to the game by implementing it and the enabling it through the Control Panel.

We call modifier a category of ways to modify game mechanics (e.g. spells, artifacts, skills, achievements) and we call item an instance of a modifier (e.g. **a** specific spell, **a** specific artifact, **a** specific skill). Note that item may not be a "physical" object; for example a skill is a player ability, not something he holds. But we will use the term item for simplicity.

## Implementing Modifiers

There should be a Modifier top-level class/model that would be inherited by other modifiers. This class should set the generic attributes and methods used by each modifiers.

The modifier name is the name of the class.

Attributes would be:
  * name: a unique name/identifier for the item that would be present to the user
  * description: a description of the item: what it does, maybe some history/storyline
  * icon: an image/graphical representation of the item
  * type: a type for the item (for example, if something a player would wear items their type be: armor, ring, amulet, helmet, gloves, boots etc.)
  * available: item is available for use
  * list of constraints: what constraints should be satisfied in order for the player to use the item (price, level requirement, game history)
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

    A spell scroll is an item that may be used by a player cast positive effects on himself or an ally, or to cast negative effects on an enemy for a limited amount of time. Spell scrolls are usually bought.

    The cast action is called by the player holding the spell scroll. The uncast action does nothing.

    A spell scroll item possesses an additional attribute, duration: the duration of the effect of the spell.

3. Skills

    Skills are player abilities; they are not items and cannot be removed from the player. A skill has no price and is gained when a player gets to a new level. Whenever a skills get to a player its effects are instantaneous.

4. Badges

    A badge is a reward for doing a specific action: running a quest, buying a spell. It signals the player has at least once done the specific action. The badge has no effect on a player other then being displayed in her player profile. Badges may be considered to be removable in case the player does something unworthy.

5. Achievements

    Achievements are a recognition of a rather spectacular action such as winning a streak of 5 challenges, completing the quest in less than quarter of a time or others. Similar to a badge an achievement has no effect on a player than being displayed in her player profile. Achievements are part of that player's history and may not be removed.

## Effects

Effects are the updates to a player's stats or game behavior, caused by modifiers. For example an artifact worn by a player could have the effect of allowing him to get 50% bonus when answering a question of day; or a spell cast on player could have the effect of disabling him the ability to run challenges; or a skill of a player may allow her to get an extra question when running a challenge.

Effects are described by formulas, dubbed "Effects Formulas". These formulas are basically implemented in game, and the privileged user may customize some terms in the formulas (e.g. provide $perc bonus, and customize $perc to be either 25% or 50%).

Effects are enabled and customized in game and then attached to a modifier item. A modifier item may use multiple effects, though it would mostly be a single one, to keep things simple.

## Constraints

Constraints are requirements that a player should satisfy in order to get an item. Such constraints may be the item cost, level requirement, actions in player history, the presence of items in player profile.

Constraints may also be implemented in a formula fashion, similar to effects.

Constraints are implemented and then customized to the privileged user to be attached to a given item.

## Triggers

Triggers are actions that take place when a certain condition is met. There may be player triggers (when a player completes a quest in a given time, when a player reaches a certain level), or game triggers (when a quest ends, when a certain day in a game is reached). A trigger is made of two components: a condition and an action. Triggers are the basis for gaining skills and achievements, though they may be used for other items as well.

## Actions on Modifiers

Modifiers may be added, removed, changed or used during the game. The actions are listed below.

1. Create a modifier item

    A modifier item may only be created by a privileged user. This item may be any type of modifier (spell, artifact, skill, badges, achievements). A user would provide:
    * the item name
    * the item description
    * the item icon
    * the item type (if any)
    * whether the item is available in game
    * list of effects the item would have on the user: select an effect formula and then customize it for the game
    * list of constraints for acquiring the item

2. Edit item

    Editing the item points the user to a screen that allows him to update any of the above attributes. He may remove or add certain effects or constraints.

3. Remove item

    When an item is removed it will no longer be available in the game. All constraints and effects are removed as well.

4. View item

    Any type of user may view the item and its characteristics: all attributes from above.

5. Acquire item

    A player may acquire an item provided all constraints are satisfied. This is only available for spell scrolls and artifacts.

6. Sell item

    A given item possessed by a player may be sold, if the interface allows this.

7. Use item

    After acquiring an item, a player may use the item. Specific use for the item is only available for spell scrolls. Artifacts and skills are "used" the moment they are acquired/gained, and badges and achievements have no effects, so there is no use action.

## Actions on Effects and Constraints

Effects and constraints are to be implemented as formulas. The game defines a set of possible effects and constraints and computation formulas for them, similar to any other formula. For each to be implemented, one would define, in the source code, the following:
* constraint/effect name (identifier: _chall-points-bonus_, _resource1-cost_, _minimum-level_)
* constraint/effect description
* constraint/effect type (if applicable)
* constraint/effect owners (where it is applicable: _spell_, _artifact_)
* constraint/effect default expression (for example: _30*{level}_, _5_, _300-2*{level}_)

Inside the source code implementation, one would implemented the apply method, where the actual expression would be applied and the result is provided in the return value. Each time a spell is cast, or an artifact is acquired the apply method of its effects will be called. Each time a user wants to acquire a an artifact or a spell scroll the constraints must be met.

Effects and constraints are not visible in any way to the unprivileged user, except for the description of the artifact, skill or spell scroll.

To privileged users, effects and constraint instances may be added or removed from modifier items. When adding or editing an effect (from the create or remove screen for modifier items), one would select an effect that is owned by the modifier type and then be able to alter its expression.

## Actions on Triggers

Triggers are quite to similar to effects. Triggers are the mapping of an effect to a specific situation. One may consider the casting of a spell to be a trigger. Any running of an effect is cause by a trigger.

A trigger is implemented in a certain area of code such that, when that area is reached, provided the trigger is active, its effect will be applied. The condition/code placing of the trigger is predefined in the implementation; it is identified by an identifier string. Initially there is no effect attached to it: the trigger is disabled.

In Control Panel the privileged user may enable a trigger by providing an effect to it. One may provide multiple effects to a trigger by enabling the trigger multiple times. For example, if the user wishes to enable a trigger that delivers gold to all users in a given day, one would:
* select the _on day each player_ trigger
* fill the trigger expression with the day
* select the effect _give gold_ and fill its expression

At the beginning the trigger implemented in game would be inspected. If that particular day is reached gold is delivered to all players.

Triggers may be enabled on a per-game basis, for example one could add specific triggers only for the quest game, or only for the challenge game.

## Sample Triggers

This is an initial list of triggers that may be implemented inside wouso. Other triggers may be implemented as well. These are only conditions, effects are to be defined elsewhere.

### Player Triggers

1. on-level-any-player
    * Description: Run effect on player when reaching a given level.
    * Data to be filled: On what level will the effect take place: may be any, or may be specific level.
    * Effect: What is the effect when trigger is run (e.g. give resource, give artifact, give badge)

2. on-level-any-player-of-group
    * Description: Run effect on any player of a selected group when reaching a given level.
    * Data to be filled: On what level will the effect take place; what group must the player be part of in order for the effect to take place.
    * Effect: What is the effect when trigger is run (e.g. give resource, give artifact, give badge).

3. on-resource-type-any-player
    * Description: Run effect on any player when reaching a given resource amount.
    * Data to be filled: What type of resource and what amount of that resource.
    * Effect: What is the effect when trigger is run (e.g. give resource, give artifact, give badge).

4. on-any-day-any-player
    * Description: Run effect at the beginning of every day on each player.
    * Data to be filled: None
    * Effect: What is the effect when trigger is run (e.g. give resource, give artifact, give badge).

5. on-day-any-player
    * Description: Run effect at a specific day on each player.
    * Data to be filled: What day will the effect take place?
    * Effect: What is the effect when trigger is run (e.g. give resource, give artifact, give badge).

### Game Triggers

1. on-quest-end-players-complete
    * Description: Run effect when quest ends on players who completed the test.
    * Data to be filled: None
    * Effect: What is the effect when trigger is run (e.g. give resource, give artifact, give badge).

2. on-quest-end-players-quest-level
    * Description: Run effect when quest ends on players who reached a given level inside the game.
    * Data to be filled: What level in the quest should players have reached?
    * Effect: What is the effect when trigger is run (e.g. give resource, give artifact, give badge).

3. on-quest-start-any-player
    * Description: Run effect on any player who starts the quest.
    * Data to be filled: None
    * Effect: What is the effect when trigger is run (e.g. give resource, give artifact, give badge).

4. on-quest-start-player-of-group
    * Description: Run effect on any player of a given group who starts the quest.
    * Data to be filled: What group must the player be part of in order for the effect to take place.
    * Effect: What is the effect when trigger is run (e.g. give resource, give artifact, give badge).

5. on-challenge-run-players
    * Description: Run effect on players at the running of a challenge.
    * Data to be filled: None
    * Effect: What is the effect when trigger is run (e.g. give resource, give artifact, give badge).

6. on-challenge-end-winning-player
    * Description: Run effect on winning player of a challenge.
    * Data to be filled: None
    * Effect: What is the effect when trigger is run (e.g. give resource, give artifact, give badge).

7. on-challenge-end-losing-player
    * Description: Run effect on losing player of a challenge.
    * Data to be filled: None
    * Effect: What is the effect when trigger is run (e.g. give resource, give artifact, give badge).

8. on-challenge-end-draw
    * Description: Run effect on both players when challenge ends in a draw.
    * Data to be filled: None
    * Effect: What is the effect when trigger is run (e.g. give resource, give artifact, give badge).

9. on-number-of-challenges-run-any-player
    * Description: Run effect on player after running number of challenges.
    * Data to be filled: Number of challenges to be run in order to trigger the effect.
    * Effect: What is the effect when trigger is run (e.g. give resource, give artifact, give badge).

10. on-number-of-challenges-run-in-a-day-any-player
    * Description: Run effect on player after running number of challenges.
    * Data to be filled: Number of challenges to be run in order to trigger the effect.
    * Effect: What is the effect when trigger is run (e.g. give resource, give artifact, give badge).

11. on-number-of-challenges-won-any-player
    * Description: Run effect on player after winning number of challenges.
    * Data to be filled: Number of challenges to be won in order to trigger the effect.
    * Effect: What is the effect when trigger is run (e.g. give resource, give artifact, give badge).

12. on-number-of-challenges-won-streak-player
    * Description: Run effect on player after winning number of challenges in a streak (continuously).
    * Data to be filled: Number of challenges to be won in a streak in order to trigger the effect.
    * Effect: What is the effect when trigger is run (e.g. give resource, give artifact, give badge).

13. on-number-of-qotd-answered-any-player
    * Description: Run effect on player after answering number of questions of the day.
    * Data to be filled: Number of qotd answers required in order to trigger the effect.
    * Effect: What is the effect when trigger is run (e.g. give resource, give artifact, give badge).

14. on-number-of-qotd-answered-streak-any-player
    * Description: Run effect on player after answering number of questions of the day in a streak (continuously).
    * Data to be filled: Number of qotd answers in a streak required in order to trigger the effect.
    * Effect: What is the effect when trigger is run (e.g. give resource, give artifact, give badge).

15. on-number-of-qotd-correctly-answered-any-player
    * Description: Run effect on player after answering number of questions of the day correctly.
    * Data to be filled: Number of correct qotd answers required in order to trigger the effect.
    * Effect: What is the effect when trigger is run (e.g. give resource, give artifact, give badge).

16. on-number-of-qotd-correctly-answered-streak-any-player
    * Description: Run effect on player after answering number of questions of the day correctly in a streak (continuously).
    * Data to be filled: Number of correct qotd answers in a streak required in order to trigger the effect.
    * Effect: What is the effect when trigger is run (e.g. give resource, give artifact, give badge).