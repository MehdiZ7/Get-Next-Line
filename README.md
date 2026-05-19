# Get Next Line

## 📖 About the Project
**Get Next Line** (GNL) is a project from the 42 school curriculum. The aim of this project is to create a function that reads a continuous stream of data from a file descriptor and returns it line by line. It is a fundamental project that introduces the concept of static variables in C and deepens the understanding of system calls like `read()`, memory allocation, and file manipulation.

## ⚙️ Function Prototype
```c
char *get_next_line(int fd);
```

### Parameters
* `fd`: The file descriptor to read from.

### Return Value
* Returns a string containing the text read from the file descriptor, including the `\n` character (if present).
* Returns `NULL` if there is nothing else to read or if an error occurred.

## 🚀 Features
* Can read from standard input, files, or any other valid file descriptor.
* Defined and flexible buffer size at compile time using the `-D BUFFER_SIZE=n` flag.
* Optimized memory management, ensuring no hidden memory leaks.

## 🛠️ Usage

To use the `get_next_line` function in your project, you'll need the following files:
* `get_next_line.c`
* `get_next_line_utils.c`
* `get_next_line.h`

### Compilation Example
You should compile these files alongside your main program. Depending on your needs, you can easily change the buffer size during compilation:

```bash
gcc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c -o gnl_program
```

### Try it out in your code
Here is a quick example of how you can use it to read a file (`main.c`):

```c
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include "get_next_line.h"

int main(void)
{
    int     fd;
    char    *line;

    fd = open("test.txt", O_RDONLY);
    if (fd == -1)
        return (1);
    
    while ((line = get_next_line(fd)) != NULL)
    {
        printf("%s", line);
        free(line);
    }
    
    close(fd);
    return (0);
}
```

## 🧠 What I Learned
* Advanced use of pointers and arrays.
* Differences between memory allocations: `malloc` and `free`.
* Using `static` variables to preserve state across multiple function calls.
* File descriptor management and operations.
