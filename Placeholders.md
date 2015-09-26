# Placeholders
This is just an API/Placeholder list for other plugins to use.


## API usage example from another plugin
`       
$manager = $this->getServer()->getPluginManager();      
/\* Input: "Your ip is {ip}" \*/      
$msg = "Your ip is {ip}";        
if(($placeholders = $manager->getPlugin("Placeholders")) !== null){      
    /\* Output: "Your ip is 192.168.0.18" (Player's IP) \*/       
    $msg = $placeholders->Placeholders($msg, $player);         
}       

`         
