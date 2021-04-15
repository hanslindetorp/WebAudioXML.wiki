[[Pointer Events|https://developer.mozilla.org/en-US/docs/Web/API/PointerEvent]] are automatically recognized by WebAudioXML. If the current platform does not support the [[Pointer Events|https://developer.mozilla.org/en-US/docs/Web/API/PointerEvent]], it falls back on [[Mouse Event|https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent]]. In addition to the properties found in the Mouse- and Pointer Events, WebAudioXML also calculates relative X and Y values to indicate the position and movements in percent. These values are relX, relY, relMoveX and relMoveY. They refer to the element specified in the "interactionArea"-attribute for the [[Audio]] element or to the whole screen if not specified.


```XML
<frequency follow="relX" map="0, 100, 0, 20000"></frequency>
```

### Standard TouchEvent properties
* [[screenX|https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/screenX]]
* [[screenY|https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/screenY]]
* [[clientX|https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/clientX]]
* [[clientY|https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/clientY]]
* [[pageX|https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/pageX]]
* [[pageY|https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/pageY]]
* [[radiusX|https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/radiusX]]
* [[radiusY|https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/radiusY]]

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
    <Envelope adsr="100 100 50 20" trig="pointer" max="1"></Envelope>
  </gain>
</GainNode>
```