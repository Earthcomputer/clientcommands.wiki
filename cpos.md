# `/cpos`

This command allows for converting coordinates (that may be user-specified), between all three dimensions.

For every block traveled in the Overworld (in the X and Z directions), it is equivalent to 8 blocks in the Nether. The End has a 1:1 ratio with the Overworld's coordinates.

## Usage

```sh
/cpos [(from|to) <source/target_dimension> [(to|from) <target/source_dimension> [<coordinates in source_dimension>]]]
/cpos [(from|to) <source/target_dimension> [<coordinates in source_dimension>]]
/cpos [<coordinates in source_dimension>]
```

If _____ is unspecified...

&nbsp;&nbsp;&nbsp;&nbsp;`<coordinates in source_dimension>`: acts as if `~ ~ ~` was inputted

&nbsp;&nbsp;&nbsp;&nbsp;`<source/target_dimension>`: by default the Nether; if the other is specified to be the Nether, then the Overworld. If neither are inputted, then `<source_dimension>` is the dimension the player is currently in, and `<target_dimension>` is the Nether.

It is possible for no arguments to be specified (as they are _all_ optional, being surrounded by `[]`).

### Examples