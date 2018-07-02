# Button
* [JFXButton](#jfxbutton)
* [Styling JFXButton](#styling-jfxbutton)

## JFXButton
The `JFXButton` is a [material design compliant](https://material.io/guidelines/components/buttons.html#) implementation of a button for JavaFX.

![Alt text](http://jfoenix.com/gif/button.gif "Button Demo")

## Styling JFXButton
`JFXButton` uses the the default style class `.jfx-button` and defines the following CSS properties. 

| CSS Property  | Values        | Default|
| ------------- |:-------------:| -----: |
| -jfx-button-type | FLAT, RAISED | FLAT |
| -jfx-disable-visual-focus | true, false | false |


```css
/*Flat button example */
.jfx-button {
     -jfx-button-type: FLAT;
     -fx-background-color: white;
     -fx-text-fill: black;
}

/*Raised button example */
.jfx-button {
     -jfx-button-type: RAISED;
     -fx-background-color: blue;
     -fx-text-fill: white;
}
```