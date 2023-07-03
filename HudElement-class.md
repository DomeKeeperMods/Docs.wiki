## HudElement class
Dome Keeper has its own class for managing HUD elements called `HudElement`. This class comes with three properties that are important to understand.

### Size
The `size` property determines the size of the HUD element relative to a grid with a 6 pixel size. It is specified using a Vector2, where each component represents the number of grid units. For example, if an element has a real size of 18x18 pixels, its `size` property should be `Vector2(3, 3)` since 18 divided by 6 equals 3.

### Layout Priority
The `layoutPriority` property determines the order in which elements are placed relative to each other. Elements with lower priority values are placed before elements with higher priority values. For example, if you have an element with priority 5 and another with priority 6, the one with priority 5 will be placed first, followed by the one with priority 6.

### Layout Weight
The `layoutWeight` property determines the preferred position of an element within the HUD grid.

By assigning different values to the layoutWeight, you can influence the positioning behavior. If all elements have the same weight (e.g., (1, 1)), they will form a triangle in the corner of the screen, assuming they are small enough.

However, if an element has a higher weight in one dimension (e.g., (10, 1)), it will have a higher "cost" associated with moving further in that dimension. As a result, the system will try to find a placement that minimizes this cost and positions the element close to the corner. For example, an element with a layoutWeight of (10, 1) will likely end up close to the left side of the screen and stacked upwards.

By using these properties, you can easily control the size, order, and positioning of HUD elements.

## Colors
Most HUD elements are colored using Dome Keeper's palette swap / Style system. You can read more about it [here](https://github.com/DomeKeeperMods/Docs/wiki/Style-class)