# Slider
* [JFXSlider](#jfxslider)
* [Styling JFXSlider](#styling-jfxslider)

## JFXSlider
The `JFXSlider` is a [material design compliant](https://material.io/guidelines/components/sliders.html#) implementation of a slider for JavaFX.

![Alt text](http://jfoenix.com/gif/slider.gif "Slider Demo")

## Styling JFXSlider
`JFXSlider` uses the the default style class `.jfx-slider` and defines the following CSS properties. 

| CSS Property  | Values        | Default|
| ------------- |:-------------:| -----: |
| -jfx-indicator-position | LEFT,RIGHT | RIGHT |

```css

/* Styling the slider track */
.jfx-slider > .track {
     -fx-background-color: yellow;
}

/* Styling the slider thumb */
.jfx-slider > .thumb {
     -fx-background-color: green;
}

/* Styling the filled track */
.jfx-slider > .colored-track {
     -fx-background-color: green;
}

/* Styling the animated thumb */
.jfx-slider > .animated-thumb {
     -fx-background-color: green;
}

/* Styling the slider value text inside animated thumb */
.jfx-slider .slider-value {
     -fx-fill: white;
     -fx-stroke: white;
}

```