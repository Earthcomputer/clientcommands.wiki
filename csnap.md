# `/csnap`

This command allows you to teleport to precise coordinates within 1 block of your current location.

Using this command with no arguments will toggle "click-to-snap" mode, where you can right-click on a location to snap to it.

## Usage:

```
/csnap [<pos>]
```

- **Toggle Click-to-Teleport Mode:** `/csnap`
  - When this mode is enabled, the player can right-click on a block within 1 block distance to teleport to it.
  - If the player is flying, clicking on the wall, clicking too far away, or there is not enough space to stand, the teleport will fail.
  - Typing `/csnap` again disables this mode.
- **Teleport to Coordinates:** `/csnap <pos>`
  - The `<pos>` supports tilde (`~`) and caret (`^`) notations for relative or local coordinates.