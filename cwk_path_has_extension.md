## Signature
```C
bool cwk_path_has_extension(const char *path);
```

## Description
This function determines whether the submitted file path has an extension. This will evaluate to true if the last segment of the path contains a dot. In order to read more information about the extension see [[cwk_path_get_extension]].

## Parameters
 * **path** The path which will be inspected.

## Return Vaue
Returns ``true`` if the path has an extension or ``false`` otherwise.

## Example
```C
#include <cwalk.h>
#include <stdio.h>
#include <stddef.h>

int main(int argc, char *argv[])
{
  const char *path, *extension;
  size_t length;

  path = "/my/path.txt";
  if (cwk_path_has_extension("/my/path.txt")) {
    printf("yes.");
  } else {
    printf("no.");
  }

  return EXIT_SUCCESS;
}
```

Ouput:
```
yes.
```