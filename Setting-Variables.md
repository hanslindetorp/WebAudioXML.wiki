WAXML can listen to any event on any HTML element and set a variable as a result. The value can either be a predefined value or a property of the target element:

ex:

#### HTML
```HTML
<!-- setting a variable to a defined value -->
<button data-waxml-click-set="variable1=100">Set variable to 100</button>

<!-- setting a variable to 1 or 0 depending on the checked state of the element -->
<button data-waxml-click-set="variable1=this.checked">Set variable to the checked state (1 or 0)</button>

<!-- setting a variable to the current value of the element (typically a slider) -->
<input min="0" max="100" value="0" data-waxml-input-set="variable1=this.value" />

<!-- setting a variable to the current time in a video -->
<video data-waxml-timeupdate-set="variable1=this.currentTime">
  <source src="video.mp4" />
</video>
```

Please read more about [[HTML attributes]]
