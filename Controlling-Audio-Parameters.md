All [[parameters|https://developer.mozilla.org/en-US/docs/Web/API/AudioParam]] specified by [[Web Audio API|https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API]] can be set and controlled by WebAudioXML. The available parameters for a specific element depends on the actual [[Web Audio Node|https://developer.mozilla.org/en-US/docs/Web/API/AudioNode]] type. Please refer to the [[Web Audio API|https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API]] documentation for details.

#### Units
All values uses the same units as specified by the [[Web Audio API|https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API]] documentation. I.e. time values are specified in seconds, gain values are ranging between 0 - 1, frequency are specified in Hz etc. There are some possibilities to override this behavior:

* Time values can be specified using milliseconds if specified using the attribute "timeUnit". It is inherited through the hierarchy of child nodes and can typically be specified in the root [[Audio]] element. (it is not inherited into external files). 
```XML 
<Audio timeUnit="ms"></Audio>
```
* Gain leves can be specified using "dB" instead of a power value. I.e. gain="0.5" is the equivalent of gain="-3db". Read more about the relation between decibels and power values: https://en.wikipedia.org/wiki/Decibel
```XML
<GainNode gain="-3dB"></GainNode>
<GainNode gain="0.5"></GainNode>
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
The follow-attributes specifies a variable that should be watched and followed. There are built in Variables for easy integration with [[Mouse]], [[Pointer]], [[Touch]] and [[DeviceOrientation]]. It's also possible to refer to a custom variable that is set by an external javascript function using the following syntax:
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
For external variable to make sense in an audio application they typically need to be mapped from its value range to the target value range.  I.e. a variable that varies between 0 - 100 might need to be mapped to a parameter that should vary between 20-20000. The first four values in the "map"-attribute refers to:

1. Minimum input value
2. Maximum input value
3. Minimum output value
4. Maximum output value

If the Minimum and maximum input values are swapped, an inverted mapping will happen.

```XML
<frequency follow="relX" map="0, 100, 20, 20000"></frequency>
```
"relX" is one of WebAudioXML's built-in variables referring to the relative X-position (in percent) of the pointer (relative to the screen or to a specified HTML element).

##### Linear or exponential
The example above maps the value linearly from 0 - 100 to 20 - 20000 which is not always preferred. Therefor a fifth value can be added to the "map"-parameter to control the exponential curve used to map the values. If set to a number, that number will be used as an exponent. This means that:

```XML
<frequency follow="relX" map="0, 100, 20, 20000, 2"></frequency>
```

is mapped using the following formula where "x" refers to the relative (0-1) incoming value of the variable:

```javascript
outputVal = Math.pow(x/100, 2) * (20000-20) + 20;
```

There is also an option to specify a custom formula (using x as the relative (0-1) incoming value). The example below shows how to specify a formula that creates the same result as above using a Math formula instead of the number 2:

```XML
<frequency follow="relX" map="0, 100, 20, 20000, Math.pow(x, 2)"></frequency>
```



#### steps
In some cases i.e. frequency, it would make sense to snap the value to steps. This is achieved by using the steps attribute with comma- or space separated values. The following example maps the incoming value (relative X position of the pointer) to a frequency which is snapped to scale steps according to C major scale between the MIDI note values between 60 to 84 (middle C + 2 octaves):

```XML
<frequency follow="relX" map="0, 100, 60, 84, MIDI" steps="0 2 4 5 7 9 11 12"></frequency>
```
In this case, the fifth value of the "map"-attribute is used to indicate that the output value shall be converted from MIDI note values to frequency values. The values in the "steps"-attributes are the offsets in semitones from the minimum output value. The last value is the distance from the minimum output value where the where the values are repeated. In this example the last value is "12" which indicate that the offset pattern "0 2 4 5 7 9 11" is repeated each 12th semitone between the values 60 - 84. 
There are many creative ways to use steps to make up your own scales. Here are some:


steps | scale | pitches
----- | ----- | -------
0 2 4 5 7 9 11 12|Major|C D E F G A B C
0 2 3 5 7 8 10 12|Aeolic Minor|C D Eb F G Ab Bb C
0 2 4 7 9 12|Pentatonic Major|C D E G A C
0 3 5 7 10 12|Pentatonic Minor|C Eb F G Bb C
0 3 5 6 7 10 12|Minor Blues|C Eb F F# G Bb C
0 2 | Whole Tone|C D E F# G#...
0 1 | Chromatic|C C# D D# E F...
0 2 3 | Diminished scale|C D Eb F F# G# A B C
0 0.5 | Quarter Tone|500 cents per interval
0 2.04 3.86 4.98 7.02 8.84 10.88 12|Just Intonation Major|C D E F G A B C (ish)

Read more on just intonation: [[https://en.wikipedia.org/wiki/Just_intonation]]

#### Delay
There is also a way of specifying a delay after which the property follows the variable. One useful posibility for this is to let a gesture (with i.e. relX and relY) be used for some properties in real time and some with a delay causing a echo effect for the actual gesture but the audio data is possibly changed in different ways the first and the second time.

#### Range
The range-attribute defines one or several ranges within the range set by minimum and maximum input values where the mapping shall happen. Ranges are defined with comma separated numbers connected with three dots. The following example makes value mapping in the range between 0 - 20 and 80 - 100. If the incoming value is between 20 and 80, the output value will be set to the minimum output value. T

```XML
<frequency follow="relX" range="0...20, 80...100" map="0, 100, 0, 20000"></frequency>
```
* If the input is 0, the output will be 0
* If the input is 10, the output will be 10000
* If the input is 21, the output will be 0
* If the input is 79, the output will be 0
* If the input is 80, the output will be 0
* If the input is 90, the output will be 10000
* If the input is 100, the output will be 20000

#### Curve
An alternative to map the value from a minimum value to a maximum value can be changed. If the curve attribute is set, the incoming value will be mapped between incoming and outgoing values using different curves. One example is "bell" which uses a bell curve shape reaching it's maximum value between the minimum and maximum values of the range. If the curve attribute has several values they will map to the corresponding range. I.e. the first curve value correspond to the first range and the second curve correspond to the second range and so forth.

Possible values for curve:
* bell
* sine
* half-sine
* triangle
* linear (default)

#### Level
Every range can have its relative level set in percent. In the same way as "curve", it can have on or several values applying to the corresponding range. It works together with the "max"-attribute. If level is for a range is set to "100", the value for "max" will be reached. If set to "50" only 50% of the "max" attribute will be reached.