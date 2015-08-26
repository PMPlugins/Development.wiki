WorldStats enables you to read amount of players in a specific world, run commands and teleport to the world specified. This guide aims to teach you how to set it up correctly.
<p> 
First, run the server once and stop it. </BR>
The config will look like this:

```
#Ignore me...
- sign_trigger: "worldstats"
- sign_final_change: "[WorldStatus]"
```

The context is very clear. One is the before and one is the after. Change it to suit your needs.</BR>
If you use the default, it is simple. Place a sign that says 'worldstats' on the first line and a world name on the second line. It will auto-switch into [WorldStatus]. YAY! Finished!
</p>
BTW, remember you need to be op or have the permission node "worldstats" to make the signs.