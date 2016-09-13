Printing assets can be done by using one of the two `print` methods.  
`AssetHandler::print` is used to print one asset by passing the name, while `AssetHandler::printAll` is used to either print all assets in a given container or print all assets that is added to the handler.

---
### `print`

```php
public function print(string $assetName, string $container = "any", string $custom = "") : string;
```

| Argument  | Type   | Description                                                                                                                         | Default               |
|-----------|--------|-------------------------------------------------------------------------------------------------------------------------------------|-----------------------|
| assetName | string | Name of the asset (or path if not created with a name) to print.                                                                    | No default, required. |
| container | string | Container to fetch the asset from. If omitted, the first asset with the given name will be fetched by checking all the containers.  | "Any"                 |
| custom    | string | Custom pattern to use when printing the asset. If omitted, the pattern set for the container will be used.                          | Empty string.         |

If no asset is found a `InvalidAssetException` will be thrown.

---
### `printAll`

```php
public function printAll(string $container = "any") : string;
```

| Argument  | Type   | Description                                                                  | Default |
|-----------|--------|------------------------------------------------------------------------------|---------|
| container | string | Container to fetch the assets from. If omitted, all containers will be used. | "Any"   |

---

### Data returned.
Both `print` and `printAll` will return HTML tags (or whatever is defined as either `custom` or the value set in settings file as `print_pattern`) ready to be printed to output.  
See [`printPattern`](#printPattern) for further description of how the print pattern is formatted.