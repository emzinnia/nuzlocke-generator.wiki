Writing custom CSS is fairly straightforward, but there a couple of gotchas. If you don't know CSS, I absolutely recommend you read up on it a bit  [like here](https://developer.mozilla.org/en-US/docs/Web/CSS) or via Codeacademy. This guide won't teach you how to write CSS per se, but it does include some gotchas and tips.

### Structure

The first recommendation is to use Right-Click > Inspect in order to see the structure of the HTML. It may not always be in sync with this document, as a word of warning, or some of the settings you're using may change the structure itself. Also note that if you are using a theme other than `Default Dark`, you may run into [specificity issues](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity), which can be a PITA.

![](https://user-images.githubusercontent.com/4407518/36299396-fa678a76-12b9-11e8-9b52-2241da6ee0aa.png)

Most commonly used css properties:

```css
.selector {
  width: 200px;
  height: 200px;
  background: red; // or hex code or rgb code, etc
  color: white;
}
```

There's no limit to what you can do -- you could even animate your Result!

### Recipes
#### Add drop shadows to Pokémon sprites

![](https://user-images.githubusercontent.com/4407518/36298857-6f01e58c-12b7-11e8-8d2f-06d5fa154f7a.png)

```css
.pokemon-image {
   filter: drop-shadow(0 0 4px black)
}
```

#### Target a specific Pokemon, or set of Pokemon

![](https://user-images.githubusercontent.com/4407518/36299487-6cf29db0-12ba-11e8-9722-5ca888bf6b4d.png)

```css
.pokemon-container[data-nickname="Zappos"] {
   transform: rotate(180deg); 
}
```

Here, we target all Electric typed containers, select the image, and apply a skew to them.

![](https://user-images.githubusercontent.com/4407518/36299673-64cdd34c-12bb-11e8-8a33-a4aaa9c5d9bc.png)

```css
.pokemon-container[data-types*="Electric"] .pokemon-image {
    transform: skew(-20deg);
}
```

Note: this would also work with `data-species="Raichu"`, etc. [Read about the attribute selector format.](https://developer.mozilla.org/en-US/docs/Web/CSS/Attribute_selectors)