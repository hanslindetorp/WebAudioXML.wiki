Note: If you only focus on one finger touch and only the X and Y coordinates, please refer to the [[Pointer]] page instead.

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
* relX - position relative to a specified element or the screen in percent
* relY - position relative to a specified element or the screen in percent
* moveX - pixels moved since touchDown
* moveY - pixels moved since touchDown
* relMoveX - percent of a specified element or the screen moved since touchDown
* relMoveY - percent of a specified element or the screen moved since touchDown

The relX, relY, relMoveX and relMoveY the variables refers to a specified element or the whole screen in percent. This element can be specified in the "interactionArea"-attribute for the [[Audio]] element or to the whole screen if not specified.

### Triggers
You can use the different touch objects to trig Audio Objects like oscillators, audioBuffers and envelopes using the attribute "trig". The following example connects the first finger (touch[0]) to trigger the envelope inside the gain property of a GainNode which is similar to press a key on a MIDI-keyboard.

```XML
<GainNode>
  <gain>
    <Envelope adsr="100 100 50 20" trig="touch[0]" max="1"></Envelope>
  </gain>
</GainNode>
```