The print pattern is what determines how a given asset is formatted when using the `print` and `printAll` methods.  
The pattern is quite easily written and uses a syntax much like blade currently does.  
There are three possible parameters to put into the pattern, and they are enclosed by `{{ }}`.  
  
| Template parameter | Description                                          |
|--------------------|------------------------------------------------------|
| `PATH`             | Full path to the asset (not the url but the path).   |
| `URL` or `URI`     | Url to the asset (relative to the project base url). |
| `NAME`             | Name of the asset.                                   |

Example:

```php
$pattern = '<script src="{{URL}}" type="application/javascript">var path = "{{PATH}}";var name = "{{NAME}}";</script>';
// Container base path in example is "/public/assets", base url is "/assets".
AssetHandler::add('test', 'js/lib/script.js', 'scripts');

$out = AssetHandler::print('test', 'scripts', $pattern);

echo $out;

// OUTPUT (formatting changed for readability reasons):
<script src="/assets/js/lib/script.js" type="application/javascript">
  var path = "/public/assets/js/lib/script.js"; 
  var name = "test";
</script>
```