# Menu creation
### `pushTextbox(const char *line1, const char *line2)`
Creates a new textbox which can have one or two lines (if one line, use an empty string `""` as the second line).

The textbox can be dismissed at any point by pressing the confirm key (referred to as the A key, bound to L or Enter). When dismissed, the menu is popped and the [next function](#setnextfuncfunctionname) is run.

### `pushMenu(CloseBehavior cb)`
Creates a new menu and pushes it to the top of the menu stack. By default this menu acts as a basic selection menu, shown on the top left of the screen, where the user can scroll up and down and select their desired option.

The CloseBehavior specifies what happens if the user presses the cancel button (referred to as the B button, bound to K by default):
* `CB_NOTHING`: The menu cannot be dismissed with the B button.
* `CB_CONTINUE`: The [next function](#setnextfuncfunctionname) is run, with the menu's menuChoice set to -1.
* `CB_CLOSE`: The menu is closed (popped).

The behavior can be modified by custom update and draw functions with [setUpdateFunc](#setupdatefuncfunctionname) and [setDrawFunc](#setdrawfuncfunctionname). If a custom update function is specified, the CloseBehavior does not apply.

### `pushTextboxMenu()`
Creates a new textbox menu. The text box menu is a combination of a [textbox](#pushtextboxconst-char-line1-const-char-line2) and a [basic selection menu](#pushmenuclosebehavior-cb).

Example from the [intro](../tree/main/src/intro.c):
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

### `void addChoice(const char *choice)`
Adds a menu choice/option.

### `setUpdateFunc(functionName)`
Sets a custom update function for the current (top) menu. The update function generally handles player input (such as pressing the A or B button). The update function is run every frame before drawing the menu.

The `functionName` doesn't need to be declared anywhere (like in a header), the function just has to be somewhere in your code, it can even be in another file.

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

### `int randomPhone()`
Draws a random phone ID from the phone pool (lower rarity phones are drawn more often). May be changed in the future when different areas have different pools.

# Drawing
### `drawBox(int x, int y, int width, int height)`
Draws a black and blue gradient box with the specified location and size. 

### `drawBoxL(int x, int y, int width, int height)`
Draws a black and **light blue** gradient box with the specified location and size. Used for phone sprites in the phone specs menu.

### `drawText(const char *text, int x, int y, Color color)`
Draws text on the screen with a basic 13px tall font. 

### `drawTextL(const char *text, int x, int y, Color color)`
Draws text on the screen with a large 29px tall font. 

### `drawTextD(const char *text, int x, int y, Color color)`
Draws text on the screen using the 13px tall digits font (with only digits and a few special characters).

### `drawTextRec(const char *text, int x, int y, int width, int height, Color color)`
Draws text with the 13px font within a rectangle's bounds, using word wrap.

### `int measureText(const char *text)`
### `int measureTextL(const char *text)`
Returns the amount of horizontal pixels that a given text will take up on the screen. `measureTextL` uses the large font instead.

Can be used for centering text in a container with this formula for the X location: `containerX + containerWidth/2 - measureText("text")/2`

### `drawTexture(const char *name, int x, int y, Color tint)`
Draws the entire texture as is, with no scaling or rotation. The name is the name of the texture loaded with `LOAD_TEXTURE` in [init.c](../tree/main/src/init.c)

### `drawTextureRec(const char *name, Rectangle source, Vector2 position, Color tint)`
Draws part of a texture specified by the source rectangle. No scaling or rotation.

### `drawTexturePro(const char *name, Rectangle source, Rectangle dest, float rotation, Color tint)`
Draws part of a texture with scaling and rotation options. The scaling is specified by the destination rectangle which is the part of the screen which will be covered by the texture.

# Miscellaneous
### `const char *F(const char *format, ...)`
Allows formatting a string with variables, such as combining a string with numbers or other strings. Uses the same formatting codes as the C function [sprintf](https://en.cppreference.com/w/c/io/fprintf).

```c
// Creates a textbox with two lines, one of them using formatting. %s is the formatting code for strings.
pushTextbox(F("Hello, %s!", g.s.name), "How are you doing today?");
```