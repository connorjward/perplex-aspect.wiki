## The code is aborting without any sort of error message. What do I do?

This can occur because the Perple_X code contains `STOP` commands when errors are encountered. Whenever such a statement is encountered the program terminates and provides no feedback (e.g. error codes) to the user. Given the restriction that the original Perple_X code should not be changed (for future compatibility), it is therefore very difficult to avoid these problems.

In order to fix the problem you should:

1) Enable Perple_X output in the program (this will be messy and confusing to read so it is disabled by default). To do this edit the `CMakeCache.txt` file and change the line reading `ALLOW_PERPLEX_OUTPUT:BOOL=OFF` to `ALLOW_PERPLEX_OUTPUT:BOOL=ON`. You should then recompile the code.

2) Run the program again and use the Perple_X output to debug the issue.