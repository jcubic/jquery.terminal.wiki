## Custom Properties

```css
.terminal {
    --color: green;
    --background: white;
    --link-color: darkblue;
}
```

## Size

```css
.terminal {
    --size: 1.5;
}
```

You can change the size depending on the size of the terminal (browser window) using media queries.

See [[Responsive Font Size|Mobile-Web-Terminal-and-Responsive-Text#responsive-font-size]]

## Style just cursor

```css
.cmd-cursor {
    --original-color: white;
}
```
## Glow
From version 2.29.0 there is css variable that can be easily used to enable glow effect:

```css
.terminal {
    --color: rgba(0, 200, 0, 0.99);
    --animation: terminal-glow;
    --glow: 1;
}
```

See [Glow Demo](https://codepen.io/jcubic/pen/yGPdRV)

## Using custom properties with formatting
You can use custom properties on a single piece of text that you render using echo.

See [[Attribute Formatter|Formatting-and-Syntax-Highlighting#attribute-formatter]].
