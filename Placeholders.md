# Placeholders
This is just an API/Placeholder list for other plugins to use.

>Notes:
> The placeholders are case-insensitive.
> $gvars contains global placeholders (like server info, and top kills)
> $svars contains personal placeholders (like IP, name, and money)
>
>
>// Example placeholders
>
>$svars["{example_placeholder}"] = "Example!";
>
>
>// You can make a placeholder out of normal text if you want
>// This will replace "this is just text" with "Another example!"
>
>$gvars["this is just text"] = "Another example!"

## API usage example from another plugin
>$manager = $this->getServer()->getPluginManager();      
    >$msg = "Your ip is {ip}";        
    >if(($placeholders = $manager->getPlugin("Placeholders")) !== null){      
      >    $msg = $placeholders->Placeholders($msg, $player);     
    >    /\* Output: "Your ip is 192.168.0.18" (Player's IP) \*/      
>} 