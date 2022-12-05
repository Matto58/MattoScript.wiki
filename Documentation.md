## Object `con`
#### Description
The console object for manipulating text in the console.

### Function `con.out <addNewLine="nl"|(any)> <text=(any)|$(varname)>`
#### Description
Prints `<text>` to the console.

#### Arguments
- `<addNewLine>`
  - Whether or not to add a new line. `"nl"` if yes, anything else if no.
- `<text>`
  - Text to print. If preceded with a dollar sign (`$`), prints the variable `$(varname)`.

#### Possible errors
- `MTS-4`: `UnassignedVar`