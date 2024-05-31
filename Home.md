# General

## Server or Client?

This mod can be used on a **client** or a **server**. Or both! 

If used on both sides, the server will take precedence.

## Backup and manual editing

All of the positions are saved in a file called _simplepositions.json_ in your `mods` folder. If you want to make a backup, simply make a copy of this file and put in somewhere save.

You can also manually _add_, _edit_ and _remove_ positions in this file. Just open it with a text editor or a dedicated JSON editor (e. g. [JSON Editor Online](https://jsoneditoronline.org/)) and type away. Make sure, that every position has a valid **UUIDv4** as its id. You could use a [online generator](https://www.uuidgenerator.net/version4) for that.

## Structure of positions

FFor every positions you need to specify a _dimension_, _list_ and _name_. The combination of these 3 labels needs to be a unique combination among all saved positions. This combination is called **FQN** (fully qualified name).

Individual positions are each assigned to a list. Lists are created on-the-fly if not present. Each list is then assigned to its respective dimension in the game.

### FQN

The FQN is is defined as `<dimension>.<list>.<name>`.

It is used to save and find positions in the database.


### Dimension

The available dimensions are:
- world _(the overworld)_
- nether
- end

### List

Lists can be freely named. Allowed characters are:
- A-Z
- a-z
- 0-9
- \- _

### Name

The name of a position can be freely chosen. Allowed characters are the same as in lists.

# How to use in-game

## Sending commands

You can interact with this mod through your chat. Type `/pos` to get suggestions on what you can do with this mod.

## Available commands

Every command needs to start with an _action_ (see below) like so: `/pos <action>` (Without the angle brackets `<>`)

Action | Description
-- |--
`/pos get` | Shows a saved position
`/pos set` | Saves the current position
`/pos update` | Updates a saved position
`/pos rem` | Removes a saved position
`/pos near` | Shows the nearest position or all positions within a radius
`/pos lists` | Shows all saved lists
`/pos help` | Shows help texts

For some of these commands, **additional arguments are necessary!**

### Showing a saved position `/pos get`

#### Usage:
```
/pos get [<dimension>].[<list>].<name>
```

Example:
```
/pos get world.bases.main
```

#### Ommitting dimension and list

Dimension and list can be ommitted and will be auto-filled with the player's current dimension and the `default` list respectively.

Example:
Command | Result
-- | --
```/pos get bases.main``` | Will auto-fill to `/pos get <current_dimension>.bases.main` based on which dimension the player is currently in.
```/pos get main``` | Will auto-fill to `/pos get <current_dimension>.default.main` based on which dimension the player is currently in.

#### Wildcards

When you are not sure what FQN the position has, that you want to find, you can instead use the **wildcard** `+` for dimension, list and/or name. Keep in mind, that ommitted dimension and list will still auto-fill like before.

Example:
Command | Result
-- | --
```/pos get +``` | Will auto-fill to `pos get <current_dimension>.default.+` and <br> show all positions that are in your current dimension and the `default` list.
```/pos get +.bases.+``` | Will get all positions that are in the list `bases` from all dimensions.
```/pos get nether.+.spawn``` | Will get all posistions that are named `spawn` and in the dimension <br> `nether` regardless of what list they are in.

#### Results

When **multiple positions** were found, the command `get` will show a list of all positions found (no coordinates).

When just a **single position** was found, it will show the coordinates and dimension of this position and if it is in the same dimension, it will show the distance to it.

### Saving a new position `/pos set`

#### Usage
```
/pos set [<dimension>].[<list>].<name>
```

Example:
```
/pos set world.bases.main
```

#### Ommitting dimension and list

See [`/pos get`](#ommitting-dimension-and-list)

#### Player position vs. targeted block

Normally, the coordinates you are standing at are saved as the new position. If you want to save the coordinates of the block you are looking at instead, you can add `target` (short alias `t`) at the end of your command.

Example:
```
/pos set lava_source target
```

#### Automatic increments

If you want to add a new position to a series of saved positions, you can use the **wildcard** `%` as a replacement for a number at the very end of the name. This will look for saved positions with the same dimension, list and name and determine the highest number in this series. The new position will be saved with the next higher number in this series.

Example:
Full name:
```
/pos set "world.outposts.pillager-%"
```

Ommitting dimension:
```
/pos set "outposts.pillager-%"
```

Using position of targeted block:
```
/pos set "pillager-%" t
```

When using the wildcard you have to enclose your [FQN](#fqn) with quotation marks.

### Updating a saved position `/pos update`

#### Usage
```
/pos update [<dimension>].[<list>].<name>
```

Documentation and examples see [`/pos set`](#saving-a-new-position-pos-set).

**Auto increments** cannot be used with `/pos update`.

### Removing a saved position `/pos rem`

#### Usage
```
/pos rem [<dimension>].[<list>].<name>
```

Documentation and examples see [`/pos get`](#showing-a-saved-position-pos-get).

**Wildcards** cannot be used with `/pos rem`.

### Showing saved positions near player `/pos near`

Show positions that are near the player. This only works for the current [dimension](#dimension).

#### Usage
```
/pos near [<radius>]
```

Ommitting the _radius_ will show the nearest position to the player, regardless of its distance.

Examples:
Command | Description
-- | --
```/pos near 20``` | Will show saved positions that are no more than 20 blocks away.
```/pos near``` | Will show the nearest position to the player.

#### Results

See [`/pos get` results](#results).

### Showing saved lists `/pos lists`

Show all lists of saved positions. This command will show lists in all dimensions.

#### Usage
```
/pos lists
```

### Get in-game help `/pos help`

This command will show you a summary of this wiki in-game

#### Usage
```
/pos help [<page>]
```

Example:
```
/pos help get
```

#### Available help pages
Page | Content
-- | --
`1` | Overview of help pages
`2` | Available commands
`3` | Overview additional help pages
`get` | Command `get`
`set` | Command `set`
`update` | Command `update`
`rem` | Command `rem`
`lists` | Command `lists`
`dim` | Explanation of dimension in FQN
`list` | Explanation of list in FQN
`name` or `fqn` | Explanation of name in FQN