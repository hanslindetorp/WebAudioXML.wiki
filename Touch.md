If you build an app for a device that supports TouchEvents, there are plenty of variables available to use for controlling WebAudio parameters. You specify which TouchEvent you want to follow using the syntax "touch[0]" for the first touched point, "touch[1]" for the second and so on.

```XML
<frequency follow="touch[0].relX" map="0, 100, 0, 20000"></frequency>
```

### Standard TouchEvent properties
* [[screenX|https://developer.mozilla.org/en-US/docs/Web/API/Touch/screenX]]
* [[screenY|https://developer.mozilla.org/en-US/docs/Web/API/Touch/screenY]]
* [[clientX|https://developer.mozilla.org/en-US/docs/Web/API/Touch/clientX]]
* [[clientY|https://developer.mozilla.org/en-US/docs/Web/API/Touch/clientY]]
* [[pageX|https://developer.mozilla.org/en-US/docs/Web/API/Touch/pageX]]
* [[pageY|https://developer.mozilla.org/en-US/docs/Web/API/Touch/pageY]]
* [[radiusX|https://developer.mozilla.org/en-US/docs/Web/API/Touch/radiusX]]
* [[radiusY|https://developer.mozilla.org/en-US/docs/Web/API/Touch/radiusY]]
* [[rotationAngle|https://developer.mozilla.org/en-US/docs/Web/API/Touch/rotationAngle]]
* [[force|https://developer.mozilla.org/en-US/docs/Web/API/Touch/force]]

### Additional properties available for WebAudioXML
* relX - position relative to screen in percent
* relY - position relative to screen in percent
* moveX - pixels moved since touchDown
* moveY - pixels moved since touchDown
* relMoveX - percent of screen moved since touchDown
* relMoveY - percent of screen moved since touchDown