# Getting started with canvas.ts

To get started, download canvas.ts from the releases page. If you are not using TypeScript however, you can download canvas.js or canvas.min.js if you would like to save some storage space.

# Draw some circles on the screen

You can view testfile.html to see a demo of multiple features combined.

# Explaining testfile.html - how to make your own

First, comes the HTML. We have some boilerplate code (head, title, doc type, blah blah blah), and inside the `body` element a canvas. However, it is EXTREMELY important that your canvas' ID is `canvas`. Your code should look like this:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Canvas.ts testing</title>
</head>
<body>
    <canvas id="canvas"></canvas>
</body>
</html>
```
Next, we have the fun part - JavaScript/TypeScript! Today, we will use JavaScript but you can repeat exactly the same process with TypeScript (except for linking) - In fact, the library is MADE for TypeScript! However, the code we will write is just very small and it doesn't make sense to use it here.

First, we link the script. For JavaScript, add `<script src="canvas.js"></script>` or `<script src="canvas.min.js"></script>` depending on which version you downloaded. For TypeScript, make your script a module (`<script src="your-ts-goes-here" type="module"></script>`), then add `import 'canvas'` to the top of your TypeScript.

Next, we should initialize the canvas. Now what does this mean?

## Initializing the canvas

#### Before mindlessly running initializeCanvas(); - I should explain to you what it does.

Behind the scenes, it runs three functions:

removeBorders() - Removes the borders such as the margin or padding from the canvas and the body

winAdapt() - Adapt the canvas size to the window size

addAdaptListener() - Run winAdapt() whenever the window is resized

## Creating the loop

Canvas.ts provides a simple but powerful loop system. Let me explain the code here -

```JavaScript
let radius = 0 // Usually a variable is set before a loop. This could really be anything, but here we use it as the radius of the circle.
loop(delay => { // We create the loop with an arrow function. The value delay is passed into it. "delay" is the delay between executing this iteration of the loop and the last one.
    console.log(delay) // Let's log the delay to the console. You wouldn't do this in a production enviroment, but it's useful for debugging.
    circle(middleX, middleY, radius); // Drawing the actual circle. The arguments are - X of the circle, the Y and the radius. Canvas.ts supplies you with middleX and middleY values, which are basically the middle of the canvas.
    radius += 0.1 * delay /* This means that each milisecond, the circle's radius will increase by 0.1.
As we are never sure that the delay between this iteration and the previous is exactly 1ms, we multiply
the "velocity" by the delay, so while the delay may not be 1ms, the "velocity" of the radius adapts. This
also means the circle will look the same on all computers, slow or fast.*/
})
```

To add this code to the HTML, just add

```HTML
<script>
    initializeCanvas();
    let radius = 0
    loop(delay => {
        console.log(delay)
        circle(middleX, middleY, radius);
        radius += 0.1 * delay
    })
</script>
```
To the HTML.

# Finishing

You just made your first Canvas.ts script. If you keep learning, you'll be able to make cool games using it!