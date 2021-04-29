# Toggle Button
* [JFXToggleButton](#JFXToggleButton)
* [Styling JFXButton](#styling-jfxtogglebutton)

## JFXToggleButton
The `JFXToggleButton` is a [material design compliant](https://material.io/guidelines/components/selection-controls.html#selection-controls-switch) implementation of a switch for JavaFX.

![Alt text](http://jfoenix.com/gif/toggle-button.gif "Toggle Button Demo")

## Styling JFXToggleButton
`JFXToggleButton` uses the default style class `.jfx-toggle-button,` and defines the following CSS properties. 

| CSS Property  | Values        | Default|
| ------------- |:-------------:| -----: |
| -jfx-toggle-color | color | #009688 |
| -jfx-untoggle-color | color | #FAFAFA |
| -jfx-toggle-line-color | color | #77C2BB |
| -jfx-untoggle-line-color | color | #999999 |
| -jfx-size | number | 10.0 |
| -jfx-disable-visual-focus | true, false | false |


```css
.jfx-toggle-button {
     -jfx-toggle-color: #009688;
     -jfx-untoggle-color: #FAFAFA;
     -jfx-toggle-line-color: #77C2BB;
     -jfx-untoggle-line-color: #999999;
     -jfx-size: 10.0;
     -jfx-disable-visual-focus: false;
}
```