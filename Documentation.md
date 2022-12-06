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

#### Example
```
con.out nl Example
```

#### Possible errors
- `MTS-4`: `UnassignedVar`

***

## No-object
### Function `var <name=$(varname)>=<val=(any)>`
#### Description
Sets <val> to variable <name>.

#### Arguments
- `<name>`
  - Variable name. If not preceded with a dollar sign, variable will not be usable.
- `<val>`
  - The value to assign to the variable. Cannot contain an equals sign.

#### Example
```
var $example=Example
```

### Function `halt`
#### Description
Halts the program.

#### Example
```
halt
```