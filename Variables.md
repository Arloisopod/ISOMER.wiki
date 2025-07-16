# Variables

## Defining a Variables

- Use the `:=` operator to define a variable.

- Use `: {data type}` after a variable name to set a type hint.

- Syntax: `$var_name: datatype := value`.

- Examples:

```LilPoly
$x := "string"

$y: number := 123

$z: float := 94.204
```

## Using a Variable

- Use `$var_name` to get the value of a variable.

- Use `$var_name.setValue(val=["value or expr"])` to change the value of a variable, You can also use `$var_name := "value or expr"`.

- Examples:

```LilPoly
System.stdout.println($x)

```

### NOTE: work in progress