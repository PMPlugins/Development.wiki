#Features
### Features of this plugin:
- Spawn all mobs, and Humans, which are fake players
- Run commands when you hit the entities
- Name the entities, and have the name always show above them

# Commands
- /slapper <type> [name]
- /nothing
- /rca <player> <command>

# Permissions
  slapper.create:  
    description: Allow using command /slapper  
    default: op  
  slapper.nothing:  
    description: Allow doing nothing  
    default: op  
  slapper.hit:  
    description: Allow harming human NPCs  
    default: false  
  slapper.rca  
    description: Allow running commands as other players  
    default: op  


# Reminders
- When making any Slapper entity, you can use {color} in the name, and it will be replaced with §.
- In the name of a Slapper entity, you can use {line} to make a new line.
- For the config, new lines and colors DO NOT matter 
(Example: Entity named 
"§aHello!  
Lots  
Of  
Lines  
§aAnd  
§bColors!", in the config: 
```yaml
Hello! Lots of Lines And Colors!:
- command
```
)

# Config
Slapper, as you know, is a very easy-to-use plugin. The only thing that may be hard for you is the config editing. By reading this, you will know how to do <b>THAT</b> in a minute!!!

<p> 
First, open the config you have:

```yaml
# Slapper commands:

# {player} will be replaced with the name of the player who hit the Slapper.
# You can also use "rca {player} <command>" to run the command AS the player.
# Use "nothing" to not run any command.

#FallbackCommand will be used if no command was found for the Slapper.

FallbackCommand: 
- nothing

ExampleAsPlayer: 
- rca {player} me is cool

ExampleAsConsole: 
- me thinks {player} is cool
```
<br>Seems hard, huh? <b><i>NO!</i></b><br>
A simple example:
    You have a Slapper named "abc". You want to run a command when you tap on it.
Solution:
    Just change it to this:
```yaml
# Slapper commands:

# {player} will be replaced with the name of the player who hit the Slapper.
# You can also use "rca {player} <command>" to run the command AS the player.
# Use "nothing" to not run any command.

#FallbackCommand will be used if no command was found for the human NPC.

FallbackCommand: 
- nothing

abc: 
- rca {player} me Tapped the Slapper called 'abc'!
```
Sooooo simple! Found it? Just change the title to your Slapper's name and use the same</br>
format to add commands and more Slapper entities. So, since you learned how to edit the config for Slapper, see you next time!