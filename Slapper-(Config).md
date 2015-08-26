Slapper, as you know, is a very easy-to-use plugin. The only thing that may be hard for you is the config editing. By reading this, you will know how to do <b>THAT</b> in a minute!!!

<p> 
First, open the config you have:

```yaml
# Slapper commands:

# {player} will be replace with the name of the player who hit the human NPC.
# You can also use "rca <player> <command>" to run the command AS the player.
# Use "nothing" to not run any command.

#FallbackCommand will be used if no command was found for the human NPC.

FallbackCommand: 
- nothing

ExampleAsPlayer: 
- rca {player} me is cool

ExampleAsConsole: 
- me thinks {player} is cool
```