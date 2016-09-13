The removal of assets is not really necessary to do, mainly cause you just don't have to add it in the first place if its not needed.  
But if wanted, it is possible by using the `AssetHandler::remove` method.  
  
```php
public function remove(string $assetName, string $container = "any") : bool;
```

| Argument  | Type   | Description                                                                                                                                                                                     | Default               |
|-----------|--------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------|
| assetName | string | Asset name or path to the asset to be removed. Path should be relative to the containers base path, that is, the same value passed in to `add` should be passed in to `remove`.                 | No default, required. |
| container | string | Name of container to remove the asset from. If omitted, the handler will try to resolve it by using the file name (`assetName`) passed in, if not found, an exception will be thrown. | "Any"                 |

In case the container can not be found a `InvalidContainerException` will be thrown.  
If asset can not be found, the method will return false, else, if an asset is found and removed, it will return true.