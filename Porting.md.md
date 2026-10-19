You can mostly copy and paste content from Mari0 and then do minimal edits to comply with the new format.

> [!TIP]
> To port levels, there's an automatic script [here](https://github.com/BrownieO/mari0-2-utilities/blob/main/tools/update_level.py).

## Differences
- In Mari0, disabling `active` act on collisions, portalling and gravity. On this fork, you should use a zero value for collision and `static`. There's also a new actor variable, `doesUpdate`