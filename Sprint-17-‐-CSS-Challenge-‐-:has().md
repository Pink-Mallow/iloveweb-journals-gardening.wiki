# CSS Challenge `:has()`
> Tuesday 9th December 2025

> Side note: [Interop](https://wpt.fyi/interop-2025) is a website that shows what css selectors supports the browser.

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

De volgende broertje/zusje die ernaast zit selecteren doe je met `+`:
```css
aside img:hover + img {
  flex-grow:1,5;
}
```


