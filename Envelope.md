The Envelope element acts as a typical [[Envelope|https://en.wikipedia.org/wiki/Envelope_(music)]] in a synthesizer. Currently it supports the standard ADSR parameters. It has to be placed INSIDE a [[Parameter]] to make sense. It has the following attributes:

### ADSR
Attack, Decay, Sustain, Release values to control the value of a [[Parameter]] over time. The time values for attack, decay and release are default using seconds as unit, but it can be set using the "timeUnit" attribute i.e. on the topmost [[Audio]] element. The sustain value is referring to the "max" attribute in percent. I.e. if thee sustain is set to "20", the sustain level will be 20% of whatever value the "max" attribute is set to.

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
        <envelope ADSR="10, 100, 40, 100" trig="touch"></envelope>
      </gain>
    </GainNode>
  </Chain >
</Audio>
```
This example shows an OscillatorNode connected through a GainNode 
