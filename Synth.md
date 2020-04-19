The Synth element is a container with [[Voice]] elements. It is used to respond to incoming events from virtual keyboards or via [[MIDI]]. A Synth element can contain multiple [[Voice]] elements to have differing notes triggering different sounds. If the Synth has two [[Voice]] elements, the first incoming event will trigger the first [[Voice]] element and the second event the second [[Voice]] element. The third event will use the first [[Voice]] and the fourth event the seconds [[Voice]] and so forth.
The Synth element does not make any sound until it receives an incoming event. If it contains [[Envelope]] elements controlling a [[GainNode|https://developer.mozilla.org/en-US/docs/Web/API/GainNode]] it will use them to trig sounds. If there are no [[Envelope]] elements inside the [[Voice]] it will turn on and off the gain of the [[Voice]] element when receiving Note On and Note Off events.
The Synth element sends the incoming MIDI notes to all subsequent elements with the "follow" attribute set to "MIDI" which makes it possible to control the frequency of an [[OscillatorNode|https://developer.mozilla.org/en-US/docs/Web/API/OscillatorNode]] to match the played MIDI note.

```XML
<?xml version="1.0" encoding="UTF-8"?>
<Audio version="1.0" timeUnit="ms">
  <Synth follow="webaudio-keyboard, change, e.note" voices="1">
    <Voice>

      <Chain>
        <OscillatorNode type="sawtooth">
          <frequency follow="MIDI"></frequency>
        </OscillatorNode>
      
        <GainNode>
          <gain>
            <Envelope adsr="100, 200, 50, 200" max="1"></Envelope>
          </gain>
        </GainNode>
      
      </Chain>
    </Voice>
  </Synth>
</Audio>
```

This example shows a Synth with one [[Voice]] element that contains a [[Chain]] element. This [[Chain]] contains an [[OscillatorNode|https://developer.mozilla.org/en-US/docs/Web/API/OscillatorNode]] connected through a [[GainNode|https://developer.mozilla.org/en-US/docs/Web/API/GainNode]]. The frequency of the [[OscillatorNode|https://developer.mozilla.org/en-US/docs/Web/API/OscillatorNode]] is following the incoming MIDI events and the [[Envelope]] controlling the gain property of the [[GainNode|https://developer.mozilla.org/en-US/docs/Web/API/GainNode]] is triggered by the incoming Note on and Note Off events.