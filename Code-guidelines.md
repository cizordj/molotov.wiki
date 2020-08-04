# Code guidelines for Molotov project

The script tries to be POSIX-compliant and it depends only on project dependencies.

It is programmed in the functional paradigm, in other words, everyhing is a function, printing messages, arguments' handlers and even your mother is a function! Remember that when contributing with code, everything MUST be a function.

Each function must have one job and do it well, all functions must not have more than one argument or parameter, we shall avoid dyadic functions as much as we can.

The author's preferred editor is NeoVIM, the reason is because nvim warns about the syntax errors better than any other code editor. In the end of this document you can find configuration parameters for nvim.

## Function naming

If you are not sure how to name your functions just ask yourself:

> What is my function going to do?

Then you say:

> My function will *handle arguments*.

*handleArguments()* is the perfect name! Remember, all functions' name must be *camelCase*.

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
