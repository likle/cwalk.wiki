_(since v1.0.0)_  
Determine whether the path is absolute or not.

## Description
```C
bool cwk_path_is_absolute(const char *path);
```
This function checks whether the path is an absolute path or not. A path is considered to be absolute if the root ends with a separator.

## Parameters
 * **path**: The path which will be checked.

## Return Value
Returns ``true`` if the path is absolute or ``false`` otherwise.

## Example
```C
#include <cwalk.h>
#include <stdio.h>
#include <stddef.h>
#include <stdlib.h>

int main(int argc, char *argv[])
{
  if(cwk_path_is_absolute("/my/path.txt")) {
    printf("The root is absolute.");
  } else {
    printf("The root is relative.");
  }

  return EXIT_SUCCESS;
}
```

Ouput:
```
The root is absolute.
```

## Changelog
| Version    | Description                                            |
|------------|--------------------------------------------------------|
| **v1.0.0** | The function is introduced.                            |