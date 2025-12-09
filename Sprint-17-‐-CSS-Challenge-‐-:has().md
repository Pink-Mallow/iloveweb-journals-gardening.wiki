# CSS Challenge `:has()`
> Tuesday 9th December 2025

> Side note: [Interop](https://wpt.fyi/interop-2025) is a website that shows what css selectors supports the browser.

## Challenge 1

See my codepen **Challenge 1**: [`:has()` - vingers warmen](https://codepen.io/Einanas/pen/QwNzzyK?editors=1100)

### :has()
Je kunt met has checken of de body een element heeft, bijvoorbeeld:
```css
body:has( p, h1 ) {
  background color: pink;
}
```

`label:has( input:checked )` zegt of iets aan is dan is het true. als het niet is, dan blijft het true. Je kunt de stijl aanpassen met input:

```css
label:has( input:checked ){
  background-color: var(--bg-checked-green);
}
```

Je kan je label een outline geven in plaats van je input. Dus als je tabbed, dan zie dat de label een outline krijgt en blijft the input normaal (for user interface).


***


Animate for user interactie:

```css
body:has( [type="checkbox"]:checked ) main {
  rotate:1turn;
}
```


***


Hiermee kan je selecteren welke rij wordt vorm genomen als je de checkbox met "rij" aanklikt:
```css
body:has(value [value="rij"]:checked ) form {
  flex-direction:row;
}
```

***
### Calling the brother/sister element
De volgende broertje/zusje die ernaast zit selecteren doe je met `+`:
```css
aside img:hover + img {
  flex-grow:1,5;
}
```

Dus stel je hebt dit in je html:
```html
<li aria-label="broertje" piste="rood">
  <h2>h2 met daarna p</h2>
  <p>Een paragraaf na een h2, lekker gezellig snugg tegen elkaar aan.</p>
			
  <p>Een normale paragraaf, boven en onder ruimte.</p>
</li>
```

en je wilt alléén de tekst van de eerste `<p>` aanpassen, dan doe je dit in de css:
```css
li:nth-of-type(8) h2 + p {
	margin-top:0;
	color:green;
}
```

Wil je alleen de `<h2>` binnen de li van tekst aanpassen? Dan doe je dit in de css:
```css
li:nth-of-type(8) h2:has( + p ) {
	margin-bottom:0;
	color:deeppink;
}
```

Dit doe je dan natuurlijk als je de laatste `<p>` wilt pakken:
```css
li:nth-of-type(8) p + p {
	color: purple;
}
```

***

### Side note 
- `[ ]` is alleen nodig als je een attribuut hebt. 
- `( )` gebruik je voor een element.
- `&` doe je om te nesten (read [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Nesting/Using)).
- `:required` gebruik je als je een user wilt verplichten om iets te kunnen voltooien.
- `:valid` gebruik je als de user voltooid de eisen.
- `::after`, there are others like, `::before`, `::first-letter`, and `::first-line`. `::after` creates a small piece of content after the selected element.
It doesn’t exist in your HTML — CSS makes it appear. You often use it to add:
  • Icons
  • Decorative shapes
  • Extra text
  • Clearfix (to fix layouts)
  To make it work, it always needs:
  ```css
  content: " ";
  ```
  Otherwise it won't work.

  
### Bronnen die ik heb gelezen:
- [`background-size`](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Backgrounds_and_borders/Resizing_background_images)
- [CSS Nesting with `&`](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Nesting/Using)
- [`perspective`](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Nesting/Using)
- [`content`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/content)
- [`margin-block-end`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/margin-block-end)
- [`:required`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:required)
- [`:valid`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:valid)
- [`::after`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::after). 
<br>
<br> 
<br>
<br>  

## Challenge 2

See my codepen **Challenge 2**: [`:has()` - settings](https://codepen.io/Einanas/pen/QwNzzyK?editors=1100)

```css
body:has( [value="dyslexie"]:checked ){
  font-family: "Dyslexie";
}
```
Wat je hier ziet is dat je de `body` oproept als eerst.   
De `body` verandert alleen van `font` als de body het `value="Dyslexie"` attribuut bevat.   
Zonder dat wordt de font overal niet aangepast.
