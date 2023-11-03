# Scrolling

The scrollbar is controlled by the JavaScript. This is needed when you want to have [[extensions]] like Less command. But you can turn the control of scroll if you want:

```javascript
$('body').terminal($.noop, {
    touchscroll() {
        return true;
    },
    mousewheel() {
        return true;
    }
});
```

See this [CodePen demo](https://codepen.io/jcubic/pen/poGEmPN?editors=0010)