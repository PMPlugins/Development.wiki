<h1> A simple API with all day used functions with improved features (Seriously, maybe???). </h1>
Insert this in your code onEnable:

```php
use PMPlugins\SuperAPI\SAPI;

public function onEnable(){
    $this->sapi = SAPI::getInstance();
}
```