## Custom Properties

```css
:root {
    --color: green;
    --background: white;
    --link-color: darkblue;
}
```

## Size

```css
:root {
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

## Using custom properties with formatting
You can use custom properties on a single piece of text that you render using echo.

See [[Attribute Formatter|Formatting-and-Syntax-Highlighting#attribute-formatter]].