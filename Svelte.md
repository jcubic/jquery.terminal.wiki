Here is example code that on how to use jQuery Terminal in Svelte:

```html
<script>
 import jQuery from 'jquery';
 import { onMount } from 'svelte';
 import terminal from 'jquery.terminal';
 import 'jquery.terminal/css/jquery.terminal.min.css';
 jQuery.noConflict();
 terminal(jQuery);
 export let name;
 export const termClass = 'term';
 onMount(() => {
     jQuery(($) => {
         console.log($(`.${termClass}`));
         $(`.${termClass}`).terminal({
             echo(...args) {
                 this.echo(args.join(' '));
             }
         }, {
             checkArity: false
         });
     });
 });
</script>

<main>
  <h1>Hello {name}!</h1>
  <p>Visit the <a href="https://svelte.dev/tutorial">Svelte tutorial</a> to learn how to build Svelte apps.</p>
</main>
<div class="{termClass}"></div>

<style>
 .terminal {
     width: 600px;
     margin: 0 auto;
     height: 300px;
 }

 h1 {
     color: #ff3e00;
     text-transform: uppercase;
     font-size: 4em;
     font-weight: 100;
 }

 @media (min-width: 640px) {
     main {
         max-width: none;
     }
 }
</style>
```

![Svelte Started with jQuery Terminal](https://user-images.githubusercontent.com/280241/234943594-f9cafb28-80f7-4de4-b50f-839a226ec362.png)
