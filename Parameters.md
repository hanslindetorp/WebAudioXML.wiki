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