# Checkbox
* [JFXCheckBox](#jfxcheckbox)
* [Styling JFXCheckBox](#styling-jfxcheckbox)

## JFXCheckBox
The `JFXCheckBox` is a [material design compliant](https://material.io/guidelines/components/selection-controls.html#selection-controls-checkbox) implementation of a checkbox for JavaFX.

![Alt text](http://jfoenix.com/gif/checkbox.gif "Check Box Demo")

## Styling JFXCheckBox
`JFXCheckBox` uses the the default style class `.jfx-check-box` and defines the following CSS properties. 

| CSS Property  | Values        | Default|
| ------------- |:-------------:| -----: |
| -jfx-checked-color | color | #0F9D58 |
| -jfx-unchecked-color | color | #5A5A5A|

```css
.jfx-check-box {
     -jfx-checked-color: red;
     -jfx-unchecked-color: black;
}

/* Styling checkmark */
.jfx-check-box .mark {
     -fx-border-color: white;
}
```