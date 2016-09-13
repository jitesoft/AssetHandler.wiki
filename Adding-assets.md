Currently assets are added through the `AssetHandler::add` method.  

```php
public function add(string $asset, string $assetName = "", string $container = "any") : bool
```

As long as a `file_regex` is set for a container that can be resolved to the file added, a container type name is not required, but it is recommended cause it will be a bit quicker.  
  
| Argument  | Type   | Description                                                                                                                                               | Default               |
|-----------|--------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------|
| `asset`     | `string` | Path to the asset to be added. Path should be relative to the containers base path.                                                                       | No default, required. |
| `assetName` | `string` | Asset name if named, else the asset path will be used.                                                                                                    | Empty string.         |
| `container` | `string` | Name of container to put the asset in. If omitted the handler will try to resolve this by filename and if that does not work an exception will be thrown. | "Any"                 |

The only required argument is the asset path (first arg).  
The path has to be relative to the container base path, that is, if the full path from the project root is `public/assets/js/libs/script.js` and the base path of the container is `public/assets/js` the path to pass in should be `libs/script.js`.
  
By using a asset name, one can print the asset easier by just passing in the asset name instead of the path when printing it, but this is not forced.  
  
The asset name has to be "container unique", that is, no container can contain two or more assets with the same name, only one.  
In case a new asset is added with the same name, a `AssetNameNotUniqueException` will be thrown.  
If the asset is added to a container that does not exist, a `InvalidContainerException` will be thrown, the same exception type will be thrown if no container can be determined upon adding a asset that should be resolved by file type.