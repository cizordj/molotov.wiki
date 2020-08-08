# Code guidelines for Molotov project

The project follows the [GNU Coding standards](https://www.gnu.org/prep/standards/standards.html#Command_002dLine-Interfaces) and the Unix philosophy in order to make the application simple, modular and easy to use. We also try to follow the principles of clean code avoiding duplicate code and functions with multiple behaviors, our project is fully function-oriented.

Another thing to note is, our project is POSIX-compliant and shall run on every possible shell. We do not use shell specific features like arrays in Bash.

The script is divided by functions, each function must have one job and do it well, all functions must not have more than one argument or parameter, we shall avoid dyadic functions as much as we can.

The author's preferred editor is NeoVIM, the reason is because nvim warns about the syntax errors better than any other code editor. In the end of this document you can find configuration parameters for nvim.

## Function naming

If you are not sure how to name your functions just ask yourself:

> What is my function going to do?

Then you say:

> My function will *format the chosen device*.

*formatChosenDevice()* is a good name! Remember, all functions' name must be *camelCase*.

## Sub Functions naming

Main functions are allowed to have sub-functions, it is even encouraged. However the function’s name must use the following pattern to avoid getting more attention than the parent function.

    sub_function(){
        # foo_bar
    }

The local variables still need to follow the same pattern from the global variables.

## Variables naming

When a string is used more than four times, or used in more than one function, it is reasonable to turn it into a variable. It's not mandatory though. However, global variables and constants are defined in the main function:

    defineVariables()

Variables' name must be UPPERCASE and separated by underline in case of multiple names. Example:

    VARIABLE="value"
    VARIABLE_WITH_ANOTHER_VALUE="another value"

When referencing a variable you must to use quotes like this:

    rm "$LIST_OF_FILES"
    rmdir "$TARGET_DIRECTORY"

It also applies to sub-function calls:
    
    MODULES="$(find_specific_modules)"

Feel free to define constants and strings inside your functions, but please make sure these names are available and not being used by another function.

## Braces positioning

All functions' braces must be opened this way:

    function foo(){
        bar
    }

Period.
That's that.
End of story.

## Reading order

The code is read from top to bottom, that is why we must to sort our functions this way, our project tells a story and it must be read in the right direction. Always put your functions close to each other to avoid unnecessary scroll on the source code. The top of the source code must have the functions declarations and the bottom must have the function calls. Example:

`makeDeviceBootable(){`
    `clean_mbr_partition(){`
        `# cleaning`
    `}`
    `install_extlinux(){`
        `# bar`
    `}`
    `copy_syslinux_modules(){`
        `# foo`
    `}`

    `I_AM_A_STRING="string"`
    `clean_mbr_partition    `
    `install_extlinux`
    `copy_syslinux_modules    `
`}`

This way the person who wants to read the source code will look to the bottom of the function and the one who wants write source code will give his attention to the top of the function.

## Comments

Please do not write comments inside the code, nor comment out pieces of code. Your functions' name must be enough to express your feelings and if you can't do that then you shouldn't be here.

Commented-out codes are the worst thing ever, we don't know if we can remove them or if they will be used later. Please don't write Fix-mes or To-dos in the source code, instead, open an issue on GitHub or fork it.

## Verbosity

Since our project follows the Unix philosophy it does not print anything in the standard input, thus, it passes a _--quiet_ parameter to every program it uses to make it less wordy. All possible errors must be handled in the beginning of the script before the process even start. For the sake of GNU guidelines and the Unix philosophy our project provides a _--verbose_ flag for custom printed messages.

When writing code for our project remember to make all programs work quietly, except when the *--verbose* flag is set, in this case you must to print custom messages telling the user what is being done or omit the *--quiet* option from programs whose output is useful.

## Tabs, indentation and functions size

Our tabs contains 4 spaces to prevent shell misinterpretation.

The function size is still not decided.

Do not use VIM automatic indentation (gg=G) as it breaks all code indentation.

## Nvim parameters

Sooner or later I'll post it.
