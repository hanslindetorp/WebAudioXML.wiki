The Envelope element acts as a typical [[Envelope|https://en.wikipedia.org/wiki/Envelope_(music)]] in a synthesizer. Currently it supports the standard ADSR parameters. It has to be placed INSIDE a [[parameter|Parameters]] to make sense. It has the following attributes:

### ADSR
Attack, Decay, Sustain, Release values to control the value of a [[parameter|Parameters]] over time. The time values for attack, decay and release are default using seconds as unit, but it can be set using the "timeUnit" attribute i.e. on the topmost [[Audio]] element. The sustain value is referring to the "max" attribute in percent. I.e. if thee sustain is set to "20", the sustain level will be 20% of whatever value the "max" attribute is set to. ADSR values can be either comma- or space separated.

### max
The max attribute specifies the maximum level of the output of the Envelope. It is the value reached after the attack time has passed. It is also the level referred to by the sustain level. Se above.
 
### trig
An envelope has to be triggered to work. The triggering is controlled differently depending on the context of the Envelope. If is used within a [[Synth]] element it's automatically triggered by incoming events to the [[Synth]]. It can be either from a virtual keyboard on the screen or an incoming [[MIDI]] event. If not used in a [[Synth]] (i.e. if the sound is triggered from touch events or events triggered from an event in another object (like a game) it has to be specified using the "trig" attribute. WebAudioXML has built in triggers for "mouse", "pointer" and "touch".



```XML
<?xml version="1.0" encoding="UTF-8"?>
<Audio version="1.0" timeUnit="ms">
  <Chain>
    <OscillatorNode></OscillatorNode>
    <GainNode>
      <gain>
        <Envelope ADSR="10 100 40 100" max="1" trig="touch"></Envelope>
      </gain>
    </GainNode>
  </Chain >
</Audio>
```
This example shows an [[OscillatorNode|https://developer.mozilla.org/en-US/docs/Web/API/OscillatorNode]] connected through a [[GainNode|https://developer.mozilla.org/en-US/docs/Web/API/GainNode]] whose output is connected to [[Chain]] element which is connected to the [[Audio]] main output.
The [[gain|https://developer.mozilla.org/en-US/docs/Web/API/GainNode/gain]] property of the [[GainNode|https://developer.mozilla.org/en-US/docs/Web/API/GainNode]] is controlled by the Envelope. The Envelopes ADSR attribute values are set using milliseconds because it inherits the "timeUnit" attribute from the the [[Audio]] element. The max value of the Envelope is set to "1" to make the Envelope control the gain value between 0 - 1. The trig attribute is set to "touch" to make the Envelope trig the attack and decay on any touchstart event and wait on the sustain level until a touchend is happening.


#### Delay
There is also a way of specifying a delay after trig is called. One useful posibility for this is to let a gesture (with i.e. relX and relY) be used for some properties in real time and some with a delay causing a echo effect for the actual gesture but the audio data is possibly changed in different ways the first and the second time. See [[Parameters]]
