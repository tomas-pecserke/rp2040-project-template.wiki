Some of issues are easy to understand and the developers can fix them without any other information.
However, other issues are much harder to understand because developers can't reproduce them in their computers.
That's when we'll ask you to create a "bug reproducer", which is the minimum amount of code needed to make the bug appear when executed.

## Reproducing Simple Bugs

If you are reporting a bug related to an isolated component of RP2040 Project Template, it's enough to share a small part of the code that when executed shows the bug:

```c
// src/main.c

#include "tusb.h"

int main() {
    stdio_init_all();
    printf("waiting for usb host");
    while (!tud_cdc_connected()) {
      printf(".");
      sleep_ms(500);
    }
    printf("\nusb host detected!\n");

    return 0;
}

/*
Steps to reproduce:
1. Connect the board.
2. Use your favorite terminal to open the serial port - I used screen.
3. Expect to see message "usb host detected!".

The USB host is never detected.
*/
```

## Reproducing Complex Bugs

It's better to reproduce the bug by creating a new project. To do so:

1) Create a new project from the template.
2) Now you must add the minimum amount of code to reproduce the bug.
   This is the trickiest part and it's explained a bit more later.
3) Add and commit your changes.
4) Create a [new repository](https://github.com/new) on GitHub (give it any name).
5) Follow the instructions on GitHub to add the origin remote to your local project and push it.
6) Add a comment in your original issue report to share the URL of your newly created project
   (e.g. `https://github.com/YOUR-GITHUB-USERNAME/rp2040_project_template_issue_123`) and, if necessary,
   explain the steps to reproduce (e.g. "connect to serial port", "send this data", etc.).

## Adding the Minimum Amount of Code Possible

The key to create a bug reproducer is to solely focus on the feature that you suspect is failing.
For example, imagine that you suspect that the bug is related to a CMake target definition.
Then, after creating your project:

1) Don't edit any of the default RP2040 Project Template configuration options.
2) Don't copy your original application code.
3) Create a main function and to it the minimal usage of your failing code that shows the bug.
4) Don't create or modify any other file.
5) Compile the project and run it.
6) If you can see the bug, you're done and you can already share the code with us.
7) If you can't see the bug, you must keep making small changes.

In short, the idea is to keep adding small and incremental changes to a new project until you can reproduce the bug.
