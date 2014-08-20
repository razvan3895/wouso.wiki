This is a proposal for doing group management inside wouso. It considers wouso to be a generic engine that may be used to create a variety of learning games based on the imagination and requirements of game creators.

It only consists of high level ideas, not getting into implementation or interface aspects.

Any player can be part of multiple groups. Initially a player is part of no group. Players may be dynamically added or removed from a group.

A group is a set of one or more players. Groups are a generic term that incorporates teams, classes, races, houses, countries, territories, casts, guilds.

Groups may be used for:
  * group-based leaderboards
  * providing group-based modifiers (badges, artefacts, skills, spells) to players
  * providing a sense of being a part of a team
  * group-based games inside wouso

## Groups and Group Types

A group type marks a criteria for creating groups. For example a group type may be _country_ while groups of _country_ group type would be _England_, _France_, _Germany_. A group type may be _race_ while groups of the _race_ group type would be _human_, _orc_, _elf_, _undead_. A group type may be _house_ while groups of the _house_ group type would be _Lannister_, _Stark_, _Tyrell_. Each group must have a group type.

Each group type may be a top-level group type or may have a parent group type. Having a parent group type allos the creation of group hierarchies. For example, the _race_ group type would be a top-level group type (no parent), we would then create several group types: _clan_, _nation_, _forrest_, _faction_. Each of the group types would be used to create _orc clan_ groups (such as _Blackrock_, _Shadowsong_), _human nation_ groups (such as _Azeroth_, _Lordaeron_), _elf forrests_ such as (_Kildare_, _Glademoore_) or _undead faction_ groups (such as _Necromancer_, _Demoniac_).

For the above, example we would have the following hierarchies for group types and groups:

        race +----- clan
             |
             +----- nation
             |
             +----- forrest
             |
             +----- faction


        orc (type: race)     +----- Blackrock (type: clan)
                             |
                             +----- Shadowsong (type: clan)
        
        human (type: race)   +----- Azeroth (type: nation)
                             |
                             +----- Lordaeron (type: nation)
        
        elf (type: race)     +----- Kildare (type: forrest)
                             |
                             +----- Glademoore (type: forrest)
        
        undead (type: race)  +----- Necromancer (type: faction)
                             |
                             +----- Demoniac (type: faction)

## Actions on Group Types

Actions on group types may only be undertaken by a privileged role. These actions could be:

1. Create a group type

    When creating a group type one must supply:
    * the identifier of the group type (e.g. _country_ or _race_ or _house_ or _clan_ or _nation_ or _forrest_ or _faction_)
    * the print name inside the game (e.g. _Country_, _Race_)
    * the parent group type; it may be _None_ for top-level groups or another group type
    * the parent group in case you want the group type to only be available for given group; for example you may want thr _clan_ group type to only be a group type for the _orc_ parent group. The group type (_race_) of the parent group (_orc_) must be the parent group type (_race_) of the current group type (_clan_), the one supplied right before.
    * mandatory attributes for the group type and their attribute type (e.g. attribute _leader_ or type _text_, attribute _banner_ or type _image_, attribute _slogan_ of type _text_); these mandatory attributes must be supplied by each group of this group type; the group name is not an attribute; that will have to be provided when creating a group; an image file may be marked as group image identifier.
    * optional attributes for the group type and their attribute type; these optional attributes may be supplied or ignored by each group of this group type

2. Edit a group type

    Editing a group type means editing any of the above supplied information. Attributes may only be removed if there is no instance of a group of this group type. New group type attributes may be added.

3. Remove a group type

    A group type may only be removed if there is no instance of a group of this group type. This is also the case for group type attributes.

## Actions on Groups

Actions on groups may or not require a privileged role. These actions may be:

1. Create a group

    A group may be created only if there is at least a group type. When creating a group one must supply:
    * the group type of the group
    * the group name
    * filling of mandatory attributes
    * optional filling of optional attributes
    * marking whether a group can be joined by a player or adding/removing players may only be done by a privileged role (defaults to only being done by a privileged role)

2. Edit a group

    Editing a group means editing any of the above supplied information.

3. Remove a group

    A group may only be removed if there are no players part of the group.

4. Viewing a group

    A group may be viewer by any user irrespective of its privileged role or not. This action will be done in the Game interface, not the Control Panel interface. When viewing a group, a user would be shown a page such as:

        Group Name                            rendering of group identifier image
        (shorter letters) group type print name
        Parent group type print name: The parent group of the group type (if it exists)
        Parent of parent group type print name: The parent group of the parent group type (if it exists)
        
        Attribute1: Value of attribute1
        Attribute2: Value of attribute3
        ...
        
        List of players part of the group (paged view)
        ....

    A sample view is:

        Blackrock Clan                        specific image
        Clan
        Race: Orc (this is a link to the Orc Group)
        
        Leader: Orgrim Doomhammer
        Domain: Blackrock Spire
        ....
        ....
        Players
        John DOE (link to player)
        Robert ROE (link to player)
        ...

5. Add player to a group

    Adding a player to a group may be achieved in two ways:
    * when managing a player, you may select groups to be part of
    * when managing a group, you may select players to join that group

6. Remove a player from a group

    Removing a player from a group may be achieved in two ways similar to those above.

7. Request to join a group

    A user may be able to join a group. The availability of this action depends on configuration. If a user requests to join a group that request may either be fulfilled immediately or it may need approval from a privileged role; this also depends on configuration.

8. Request to leave a group

    A user may be able to leave a group. The availability of this action depends on configuration. If user requests to leave group, it happens instaneously.
