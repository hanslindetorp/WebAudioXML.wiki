The Envelope element acts as a typical [[Envelope|https://en.wikipedia.org/wiki/Envelope_(music)]] in a synthesizer. Currently it supports the standard ADSR parameters. It has to be placed INSIDE a [[parameter|Parameter Mapping]] to make sense. It has the following attributes:


```XML
<?xml version="1.0" encoding="UTF-8"?>
<Audio version="1.0" timeUnit="ms">
  <Envelope name="env1" ADSR="10 100 40 100" max="1" trig="MIDI:NoteOn" stop="MIDI:NoteOff" />

  <OscillatorNode output="next" />
  <GainNode gain="$env1 />

</Audio>
```
This example shows an [[OscillatorNode|https://developer.mozilla.org/en-US/docs/Web/API/OscillatorNode]] connected through a [[GainNode|https://developer.mozilla.org/en-US/docs/Web/API/GainNode]] whose output is connected to the [[Audio]] main output.
The [[gain|https://developer.mozilla.org/en-US/docs/Web/API/GainNode/gain]] property of the [[GainNode|https://developer.mozilla.org/en-US/docs/Web/API/GainNode]] is controlled by the Envelope. The Envelopes ADSR attribute values are set using milliseconds because it inherits the "timeUnit" attribute from the [[Audio]] element. The max value of the Envelope is set to "1" to make the Envelope control the gain value between 0 - 1. The trig attribute is set to "MIDI:NoteOn" to make the Envelope trig the attack and decay on any MIDI:NoteOn event and wait on the sustain level until a MIDI:NoteOff is happening. Trig and stop events can be received from MIDI, OSC, HTML elements with data-waxml-[eventName]-trig/play/stop or from Javascript using the syntax waxml.trig([eventName]).

## Attributes:

### ADSR
Attack, Decay, Sustain, Release values to control the value of a [[parameter|Parameters]] over time. The time values for attack, decay and release are default using seconds as unit, but it can be set using the "timeUnit" attribute i.e. on the topmost [[Audio]] element. The sustain value is referring to the "max" attribute in percent. I.e. if thee sustain is set to "20", the sustain level will be 20% of whatever value the "max" attribute is set to. ADSR values can be either comma- or space separated.

### values
Instead of using the classic ADSR mode, any number of values and times can be specified using a comma-separated list of values. Values are in percent of the "max" attribute. The last value will be the sustain level until the envelope gets a stop event.

### times
Instead of using the classic ADSR mode, any number of values and times can be specified using a comma-separated list of values. Times are given in the time unit given by the nearest parent in its "timeUnit" attribute. Typically this is set to "ms" in the root element but can be set to "s" or "ms" at any lower step in the hierarchy. The release time falling from the last value to zero is specified by the last time value.

### loop
The envelope can be looped until it gets a stop event if loop is set to "true".

### max
The max attribute specifies the maximum level of the output of the Envelope. It is the value reached after the attack time has passed. It is also the level referred to by the sustain level. Se above.
 
### trig
An envelope has to be triggered to work. Specify the name this envelope shall listen to.

### stop
Set the event name that will cause this envelope to release.

### mode
Can be set to "legato" in order to work with MIDI NoteOn or Computer Keyboard events where multiple keys can be played simultaneously causing a legato-effect. This causes the envelope to trig ONLY if no keys are currently pressed or release ONLY if all keys are released. The [<waxml-midi-controller|[waxml-midi-controller]]> element supports this feature.

### Delay
There is also a way of specifying a delay after trig is called. One useful posibility for this is to let a gesture (with i.e. relX and relY) be used for some properties in real time and some with a delay causing a echo effect for the actual gesture but the audio data is possibly changed in different ways the first and the second time. See [[Parameters]]


### HTML attributes example:
HTML:
```HTML
<button data-waxml-pointerdown-trig="trigENV1" data-waxml-pointerup-stop="stopENV1">Trig env1</button>
```
XML:
```XML
<Envelope name="env1" ADSR="10 100 40 100" max="1" trig="trigENV1" stop="stopENV1" />
```

### Javascript example:
```HTML
<button id="env1Btn">Trig env1</button>
```
Javascript:
```javascript
let btn = document.querySelector("#env1Btn");

btn.addEventListener("pointerdown", e => {
  waxml.trig("trigENV1");
});
btn.addEventListener("pointerup", e => {
  waxml.trig("stopENV1");
});
XML:
```XML
<Envelope name="env1" ADSR="10 100 40 100" max="1" trig="trigENV1" stop="stopENV1" />
```
