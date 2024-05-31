# General

## Server or Client?

This mod can be used on a **client** or a **server**. Or both! 

If used on both sides, the server will take precedence.

## Backup and manual editing

All of the positions are saved in a file called _simplepositions.json_ in your `mods` folder. If you want to make a backup, simply make a copy of this file and put in somewhere save.

You can also manually _add_, _edit_ and _remove_ positions in this file. Just open it with a text editor or a dedicated JSON editor (e. g. [JSON Editor Online](https://jsoneditoronline.org/)) and type away. Make sure, that every position has a valid **UUIDv4** as its id. You could use a [online generator](https://www.uuidgenerator.net/version4) for that.

## Structure of positions

FFor every positions you need to specify a _dimension_, _list_ and _name_. The combination of these 3 labels needs to be a unique combination among all saved positions. This combination is called **FQN** (fully qualified name) and is defined as `<dimension>.<list>.<name>`.

> The FQN is used to save and find positions in the database.

Individual positions are each assigned to a list. Lists are created on-the-fly if not present. Each list is then assigned to its respective dimension in the game.

### Dimensions

The available dimensions are:
- world _(the overworld)_
- nether
- end

### Lists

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

Usage:
```
/pos get <fqn>
```

