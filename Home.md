# A Reusable Control in AngularJS
## Rationale
I want to share an AngularJS learning experience. The goal is to develop a reusable range slider control. 

The end result probably won't be all that useful - range slider controls are available in HTML5, and have been done before in JavaScript, JQuery, and in AngularJS.

Still, it's a good exercise and a fun way to practice and experiment with Angular. Hopefully, when it's finished, I will have a control which I understand well enough to add further features and customized behaviour.

## Development plan
Since I'm fairly new to Angular, and I don't really know what I'm doing, I will start with a tiny fragment of HTML and CSS, constructing the control from the ground up, adding features and behaviour as I go.

I'll show my work, bugs and all, as I go along.

## Specification
I am working on an AngularJS project which needs a range slider control.

This image, cropped from a mock-up, is my spec.   

![Screenshot](https://github.com/MEAN-stack/Angular-range-control/blob/master/Screenshot.jpg)

I need to be able to specify the min and max values, and, if the range extends from a negative to a positive value, then I want the negative and positive parts of the control shown in different colours.

## Starting point

I had a quick look at the HTML for some existing range slider controls. I soon came up with the following HTML fragment, comprising three nested `div` elements:

```
<div class="slider-target">
  <div class="slider-origin" style="left:60%">
    <div class="slider-handle"></div>
  </div>
</div>
```
The outermost element is the background of the control - the CSS looks like this:

```
.slider-target {
  position: relative;
  width: 90%;
  height: 20px;
  display: inline-block;
  border-radius: 4px;
  border: 1px solid #e0e0e0;
  background-color: #f0f0f0;
}
```

The next element is used to anchor the slider's handle. Its left edge position (I have set it to 60% in an HTML style attribute) is given as a percentage of the target width, overriding the value given in the CSS:

```
.slider-origin {
  position: absolute;
  top: 0;
  left: 0;
  bottom: 0;
  right: 0;
}
```

The third element is the handle itself. I have arranged the CSS so that it is centred horizontally on the left edge of the parent element (the origin) and centred vertically on the outer element (the target):

```
.slider-handle {
  position: relative;
  width: 26px;
  height: 26px;
  left: -12px;
  top: -4px;
  display: inline-block;
  border-radius: 4px;
  border: 1px solid #e0e0e0;
  background-color: #808080;
}
```

Here's what it looks like in the browser:

![Screenshot](https://github.com/MEAN-stack/Angular-range-control/blob/master/Slider1.jpg)

