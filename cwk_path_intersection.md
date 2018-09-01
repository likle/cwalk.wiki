## Signature
```C
size_t cwk_path_get_intersection(const char *path_base, const char *path_other);
```

## Description
This function finds common portions in two paths and returns the number characters from the beginning of the base path which are equal to the other path.

## Parameters
 * **path_base**: The base path which will be compared with the other path.
 * **path_other**: The other path which will compared with the base path.

## Return Value
Returns the number of characters which are common in the base path.

## Example
```C
#include <cwalk.h>
#include <stdio.h>
#include <stddef.h>
#include <stdlib.h>

int main(int argc, char *argv[])
{
  const char *path;
  size_t length;

  path = "/this/is/a/test";
  length = cwk_path_get_intersection(path, "/this/is/a/string") 
  printf("The common portion is: '%.*s'", length, path);

  return EXIT_SUCCESS;
}
```

Ouput:
```
The common portion is: '/this/is/a'
```