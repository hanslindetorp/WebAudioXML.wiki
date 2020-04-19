All [[parameters|https://developer.mozilla.org/en-US/docs/Web/API/AudioParam]] specified by [[Web Audio API|https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API]] can be set and controlled by WebAudioXML. The available parameters depends on the actual [[Web Audio Node|https://developer.mozilla.org/en-US/docs/Web/API/AudioNode]] type. Please refer to the [[Web Audio API|https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API]] documentation for details.

#### Units
All values uses the same units as specified by the [[Web Audio API|https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API]] documentation. I.e. time values are specified in seconds, gain values are ranging between 0 - 1, frequency are specified in Hz etc. There are some possibilities to override this behavior:

* Time values can be specified using milliseconds if specified using the attribute "timeUnit". It is inherited through the hierarchy of child nodes and can typically be specified in the root [[Audio]] element. (it is not inherited into external files). 
```XML 
<Audio timeUnit="ms"></Audio>
```
* Gain leves can be specified using "dB" instead of a power value. I.e. gain="0.5" is the equivalent of gain="-3db". Read more about the relation between decibels and power values: https://en.wikipedia.org/wiki/Decibel
```XML
<GainNode gain="-3dB"></GainNode>
```
* Frequency can be mapped using MIDI note numbers:
```XML
<OscillatorNode frequency="69" map="MIDI"></OscillatorNode>
```

### Static (initial) value
The attribute of an XML element sets the corresponding parameter for that [[Web Audio Node|https://developer.mozilla.org/en-US/docs/Web/API/AudioNode]]. I.e. set the frequency of an [[OscillatorNode|https://developer.mozilla.org/en-US/docs/Web/API/OscillatorNode]] using the "frequency" attribute:

```XML
<OscillatorNode frequency="880"></OscillatorNode>
```
This creates an [[OscillatorNode|https://developer.mozilla.org/en-US/docs/Web/API/OscillatorNode]] with its frequency set to 880Hz.

### Dynamic value
Any [[parameter|https://developer.mozilla.org/en-US/docs/Web/API/AudioParam]] in WebAudioXML can be controlled dynamically and linked to a variable change in an external object. WebAudioXML creates a variable watcher that notifies and updates the [[WebAudio parameter|https://developer.mozilla.org/en-US/docs/Web/API/AudioParam]] accordingly when changed. There are three key attributes to control this behavior:

#### follow
The follow-attributes specifies a [[variable|Variables]] that should be watched and followed. There are built in [[Variables]] for easy integration with [[Mouse]], [[Pointer]], [[Touch]], [[DeviceOrientation]] and [[DeviceMotion]]. It's also possible to refer to a custom variable that is set by an external javascript function using the following syntax:
```javascript
webAudioXML.setVariable(variableName, value);
```
Finally the follow attribute can be specified to create an eventListener that makes the [[WebAudio parameter|https://developer.mozilla.org/en-US/docs/Web/API/AudioParam]] update according to a event value sent to a listener in any object (that supports. the addEventListener() method)

```XML
<frequency follow="document, scroll, e.target.scrollTop"></frequency> 
```
This example adds an eventListener to the documents "scroll"-event and sets the frequency to the scrollTop value of the document body by performing the following javascript:

```javascript
document.addEventListener("scroll", e => {
  webAudioXML.querySelector(theTargetParameterElement).value = e.target.scrollTop;
});
```

#### map
For external variable to make sense in an audio application they typically need to be mapped from its value range to the target value range.  I.e. a variable that varies between 0 - 10 might need to be mapped to a parameter that should vary between 20-20000:

```XML
<frequency follow="customVariable" map="0, 10, 20, 20000"></frequency>
```

##### Linear or exponential
The example above maps the value linearly from 0 - 10 to 20 - 20000 which is not always preferred. Therefor a fifth value can be added to control the exponential curve used to map the values. If set to a number, that number will be used as an exponent 

#### steps