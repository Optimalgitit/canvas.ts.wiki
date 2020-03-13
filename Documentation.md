# Functions

# `rect(x, y, width, height, fill = true)`

Draw a rectangle on the canvas

## Arguments

### x - X level to draw the rectangle.
### y - Y level to draw the rectangle. The Y level starts from the bottom
### width - Width of the rectangle.
### height - Height of the rectangle.
### fill - Fill the rectangle or not. This is true by default.

## Examples

```JavaScript
rect(20, 20, 50, 50, true)
rect(middleX - 50, middleY - 50, 100, 100, false)
```

# `circle(x, y, radius, fill = true)`

Draw a circle on the canvas

## Arguments

### x - X level to draw the rectangle.
### y - Y level to draw the rectangle. The Y level starts from the bottom
### radius - Radius of the circle.
### fill - Fill the circle or not. This is true by default.

## Examples

```JavaScript
circle(20, 20, 25, true)
circle(middleX, middleY, 100, false)
```

# `line(x, y, x2, y2)`

Draw a line on the canvas

## Arguments

### x - 1st point X
### y - 1st point Y
### x2 - 2nd point X
### y2 - 2nd point Y

## Examples

``` JavaScript
line(20, 20, middleX, middleY)
line(40, 60, 60, 40)
```

# `fillColor(style)`

Sets the fill color using CSS styling

## Arguments

### style - CSS Style/Color to apply

## Examples

```JavaScript
fillColor("#2CA09A")
rect(30, 30, 50, 50, true)
```

# `strokeColor(style)`

Sets the stroke color using CSS styling

## Arguments

### style - CSS Style/Color to apply

## Examples

```JavaScript
strokeColor("#29H9A2")
rect(30, 30, 50, 50, false)
```

# `clear()`

Clear the screen

# `initializeCanvas()`

Runs `removeBorders()`, `winAdapt()`, and `addAdaptListener()`

# `removeBorders()`

Removes any margin or padding from the canvas and body

# `winAdapt()`

Makes the canvas the size of the browser tab

# `addAdaptListener()`

Runs `winAdapt()` on window resize

# `loop(func: (...args: any[]) => any)`

Runs the passed function with a delay as an argument infinitely

## Arguments

### func - A function that takes delay as an argument

## Examples

```JavaScript
    let radius = 0
    loop(delay => {
        console.log(delay)
        circle(middleX, middleY, radius);
        radius += 0.1 * delay
    })
```

# `keyPressed(keyStyle, functions)`

Advanced keyboard interaction.

## Arguments

### keyStyle - The keys you would like to use. Format: {forward: '[key]', backward: '[key]', left: '[key]', right: '[key]', space: `[key]`}

### functions - Functions you would like to run on keypress. For example, when keyStyle.forward is pressed, functions.forward() is run. You can also supply an `any()` function which is triggered every keypress

# `keyReleased(keyStyle, functions)`

Advanced keyboard interaction.

## Arguments

### keyStyle - The keys you would like to use. Format: {forward: '[key]', backward: '[key]', left: '[key]', right: '[key]', space: `[key]`}

### functions - Functions you would like to run on key release. For example, when keyStyle.forward is released, functions.forward() is run. You can also supply an `any()` function which is triggered every keypress



# Values

# `middleX`

Middle of the canvas on the X axis. This gets updated when `winAdapt` is called

# `middleY`

Middle of the canvas on the Y axis. This gets updated when `winAdapt is called`

# Functions NOT meant for use in a script.

# `subLoop(func: (...args: any[]) => any, dTime: number)`

The `loop()` function calls this to trigger the loop

## Arguments

### func - function to loop
### deltaTime - an argument passed by `requestAnimationFrame()`, basically the amount of ms since the first iteration

# `parseY(y)`

Usually not meant to be called outside a function. Reverses the Y position passed to a function so that the Y level starts from the bottom.

## Arguments

### y - Y level to reverse

## Returns - reversed Y level

# `calculateY(y, height)`

Makes a rectangle/rectangular object have it's Y starting position at the bottom

## Arguments

### y - Y level, this should be parsed first.
### height - Height of the rectangle/rectangular object.

## Returns - Calculated Y level

# `calcParseY(y, height)`

Runs both `parseY` and `calculateY`

## Arguments

### y - Y level
### height - Height of the rectangle/rectangular object.

## Returns - Parsed and Calculated Y Level