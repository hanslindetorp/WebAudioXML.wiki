If you build an app for a device that supports TouchEvents, there are plenty of variables available to use for controlling WebAudio parameters. You specify which TouchEvent you want to follow using the syntax "touch[0]" for the first touched point, "touch[1]" for the second and so on.

```XML
<frequency follow="touch[0].relX" map="0, 100, 0, 20000"></frequency>
```

### Standard TouchEvent properties
* screenX
* screenY
* clientX
* clientY
* pageX
* pageY
* radiusX
* radiusY
* rotationAngle
* force

### Additional properties available for WebAudioXML
* relX - position relative to screen in percent
* relY - position relative to screen in percent
* moveX - pixels moved since touchDown
* moveY - pixels moved since touchDown
* moveRelX - percent of screen moved since touchDown
* moveRelY - percent of screen moved since touchDown