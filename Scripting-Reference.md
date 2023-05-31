# Menu creation
### `pushTextbox(const char *line1, const char *line2)`
Creates a new textbox which can have one or two lines (if one line, use an empty string `""` as the second line).

The textbox can be dismissed at any point by pressing the confirm key (referred to as the A key, bound to L or Enter). When dismissed, the menu is popped and the next function is run.

### `pushMenu(CloseBehavior cb)`
Creates a new menu and pushes it to the top of the menu stack. By default this menu acts as a basic selection menu, shown on the top left of the screen, where the user can scroll up and down and select their desired option.

The CloseBehavior specifies what happens if the user presses the cancel button (referred to as the B button, bound to K by default):
* `CB_NOTHING`: The menu cannot be dismissed with the B button.
* `CB_CONTINUE`: The [next function](#setnextfuncfunctionname) is run, with the menu's menuChoice set to -1.
* `CB_CLOSE`: The menu is closed (popped).

The behavior can be modified by custom update and draw functions with [setUpdateFunc](#setupdatefuncfunctionname) and [setDrawFunc](#setdrawfuncfunctionname). If a custom update function is specified, the CloseBehavior does not apply.

### `pushTextboxMenu()`
Creates a new textbox menu. The text box menu is a combination of a [textbox](#pushtextboxconst-char-line1-const-char-line2) and a [basic selection menu](#pushmenuclosebehavior-cb).

Example from the intro:
```c
// Create a textbox menu
pushTextboxMenu();

// Set its next function (the function that checks the user's choice)
setNextFunc(checkIntroConfirmName);

// Set the textbox lines
strcpy(MENU.textbox[0], F("%s? That's your name?", g.s.name));
strcpy(MENU.textbox[1], "");

// Add choices to choose from
addChoice("Yes");
addChoice("No");
```

### `addChoice(const char *choice)`
Adds a menu choice/option.

### `setUpdateFunc(functionName)`
Sets a custom update function for the current (top) menu. The update function generally handles player input (such as pressing the A or B button). The update function is run every frame before drawing the menu.

### `setDrawFunc(functionName)`
Sets a custom draw function for the current menu. Draw functions define a custom appearance for the menu, and are run every frame.

### `setNextFunc(functionName)`
Sets the next function for the current menu. The next function is what comes next in the script chain, and is run when the menu is dismissed or a choice is confirmed.

# Menu management
### `popMenu()`
Removes the last menu from the menu stack. This is done automatically for textboxes.

# Game management
### `changeMap(int map, int x, int y)`
Warps the player to another map, with a circle transition effect. `int map` is the ID of the map, defined by the order of loading the maps in [maps.c](../tree/main/src/maps.c), where the first map loaded is ID 0. X and Y are the location in the map where the player is warped.

### `randomPhone()`
Draws a random phone from the phone pool (lower rarity phones are drawn more often). May be changed in the future when different areas have different pools.

# Miscellaneous
### `F(const char *format, ...)`
Allows formatting a string with variables, such as combining a string with numbers or other strings. Uses the same formatting codes as the C function [sprintf](https://en.cppreference.com/w/c/io/fprintf).

```
// Creates a textbox with two lines, one of them using formatting. %s is the formatting code for strings.
pushTextbox(F("Hello, %s!", g.s.name), "How are you doing today?");
```