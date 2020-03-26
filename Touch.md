If you build an app for a device that supports TouchEvents, there are plenty of variables available to use for controlling WebAudio parameters. You specify which TouchEvent you want to follow using the syntax "touch[0]" for the first touched point, "touch[1]" for the second and so on.

```XML
<frequency follow="touch[0].relX" map="0, 100, 0, 20000"></frequency>
```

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

* relX
* relY
* moveX
* moveY
* moveRelX
* moveRelY