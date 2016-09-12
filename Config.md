### Configuration file.
The configuration can be published via the `artisan vendor:publish` command.  
The file is named `asset-handler.php` and should by default contain 3 containers set up.  
  
Each asset container should be specified in the configuration file. At least one is needed for the handler to actually work.  
The default containers are `images`, `scripts` and `styles`, its recommended to check the paths and such to make sure that they are correct for your application.  

| Property      | Type        | Description                                                                                                                                           | Required |
|---------------|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|----------|
| `print_pattern` | `string`      | The pattern used by the container to format the assets when they are printed.                                                                         | Yes      |
| `file_regex`    | `string|null `| Regular expression used by the asset handler to determine what file type goes in which container when not using a container type name.                | No (defaults to nothing)       |
| `path`          | `string`      | Base path to the asset folder, relative to the project root.                                                                                                                        | Yes      |
| `url`           | `string`      | URL relative to `URL::to('/');`.                                                                                                                      | Yes      |
| `versioned`     | `boolean`     | If the container should "version" the assets by appending `?<filemtime>` to the filename (last modify time) to make sure that the file is not cached. | No (defaults to `false`)      |

