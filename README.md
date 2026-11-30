*This project has been created as part of the 42 curriculum by dalinein.*
 
# get_next_line
 
## Description
 
`get_next_line()` is a C function that returns one line at a time from a file descriptor.
 
```c
char	*get_next_line(int fd);
```
 
Calling it repeatedly reads a file, or the standard input, line by line. The goal of the project is to learn how **static variables** work, while managing buffered reading and dynamic memory.
 
- It returns the next line, including the terminating `\n`. The only exception is the last line of an input that does not end with `\n`.
- It returns `NULL` when there is nothing left to read, or when an error occurs.
- The caller must `free()` every returned line.
## Instructions
 
Compile the source files together with your own program (`main.c`). `BUFFER_SIZE` is the number of bytes requested by each `read()` call.
 
```bash
# with a chosen buffer size
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c -o gnl
 
# without the flag (the default value, 42, is used)
cc -Wall -Wextra -Werror get_next_line.c get_next_line_utils.c main.c -o gnl
```
 
## Algorithm
 
### The problem
 
`read()` works with blocks of bytes, not with lines. One call may return only part of a line, or the end of one line together with the beginning of the next ones. The extra bytes cannot be read again (`lseek` is forbidden), so they must be kept between calls.
 
### The idea
 
A `static char *storage` inside `get_next_line()` holds the bytes that were read but not returned yet. Unlike a normal local variable, it keeps its value after the function returns.
 
Each call goes through three steps:
 
1. **Fill (`fill_storage`)**: while `storage` contains no `\n`, read up to `BUFFER_SIZE` bytes into a temporary buffer, add a `\0`, and append it to `storage` with `ft_strjoin`, which also frees the old string. The loop stops when a `\n` is found or when `read()` returns 0 (end of input). If a line is already stored, nothing is read.
2. **Extract (`cut_line`)**: allocate and copy everything from the start of `storage` up to and including the first `\n`, or up to the end if there is none. This is the returned line.
3. **Clean (`clean_stash`)**: copy what comes after that `\n` into a new string (using `copy_string`) and free the old one. If nothing remains, `storage` becomes `NULL`.
### Why this approach
 
- **It reads only what is needed:** reading stops as soon as a complete line is available, instead of loading the whole file first.
- **It works with any line length:** `storage` grows as needed.
- **It works with files and standard input:** it relies only on sequential `read()` calls.
- **It is easy to follow:** each step has its own function.
**Trade-off:** every append copies the whole `storage` and searches it again for `\n`. With a very small `BUFFER_SIZE` and a very long line, the running time grows quadratically. A linked list or a buffer that doubles its capacity would reduce the copying, but would make the code more complex.
 
## Resources
 
- `man 2 read`, `man 3 malloc`, `man 2 open`
- The 42 subject for get_next_line
### How AI was used
 
- **Understanding the project:** AI was used to explain the flow of the function, in particular `fill_storage()` and `get_next_line()`, where help with these two functions was requested.