The Synth element is a container with [[Voice]] elements. It is used to respond to incoming events from virtual keyboards or via [[MIDI]]. A Synth element can contain multiple [[Voice]] elements to have differing notes triggering different sounds. If the Synth has two [[Voice]] elements, the first incoming event will trigger the first [[Voice]] element and the second event the second [[Voice]] element. The third event will use the first [[Voice]] and the fourth event the seconds [[Voice]] and so forth.
The Synth element does not make any sound until it receives an incoming event. If it contains [[Envelope]] elements controlling a [[GainNode|https://developer.mozilla.org/en-US/docs/Web/API/GainNode]] it will use them to trig sounds. If there are no [[Envelope]] elements inside the [[Voice]] it will turn on and off the gain of the [[Voice]] element when receiving Note On and Note Off events.
The Synth element sends the incoming MIDI notes to all subsequent elements with the "follow" attribute set to "MIDI" which makes it possible to control the frequency of an [[OscillatorNode|https://developer.mozilla.org/en-US/docs/Web/API/OscillatorNode]] to match the played MIDI note.

The Synth element can have the following attributes:

### follow
The "follow"-attribute is the key to make the Synth react to events. It is specified with three comma (or space) separated values:

1. The [[CSS-selector|https://www.w3schools.com/cssref/css_selectors.asp]] used to target the object to listen for
2. The event name used by the target object
3. The name of the property for the event object sent to the objects eventListener

index.html:
```HTML
...
<webaudio-keyboard keys="25" min="48" width="660" height="250"></webaudio-keyboard>
<script src="https://g200kg.github.io/webaudio-controls/webaudio-controls.js" ></script>
...
```

WebAudioXML:
```XML
...
<Synth follow="webaudio-keyboard, change, e.note"></Synth>
...
```
1. The first follow-value in this example uses the [[CSS-selector|https://www.w3schools.com/cssref/css_selectors.asp]] "webaudio-keyboard" to target the webaudio-keyboard HTML element. (webaudio-keyboard is a custom HTML-element in the [[webaudio-control|https://g200kg.github.io/webaudio-controls/webaudio-controls.js]]-library. 
2. The second value is set to "change" to be triggered by the "webaudio-keyboard" elements change-event.
3. The third value is set to "e.note" (it's possible to use either "e" or "event" as the keyword) to read the "note"-property of the event sent to the eventListener. This means that the example above results in the following javascript to be executed by WebAudioXML:

```javascript
document.querySelector("webaudio-keyboard").addEventListener("change" e => {
  webAudioXML.querySelector("Synth").play(e.note);
});
```

### voices
The maximum number of [[Voice]]es of the Synth. The more [[Voice]]es, the more CPU required.

### gain
Controls the overall output volume of the Synth. Can be set in dB or power value.

### portamento
The attribute "portamento" can be set to any value to control the transition time for oscillator frequency change. This makes it possible for oscillatorNodes to glide between notes. The portamento attribute is inherited to all child nodes but only affects the transition time for frequency change on oscillatorNodes. 


## Example

```XML
<?xml version="1.0" encoding="UTF-8"?>
<Audio version="1.0" timeUnit="ms">
  <Synth follow="webaudio-keyboard, change, e.note" voices="8">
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

This example shows a 8-note polyphonic Synth with one [[Voice]] element used to make the sound for all events received by the Synth (read more about the [[Voice]] element in its separate page). The "follow"-attribute is set to listen to the event "change" on the WebAudioXML-keyboard HTML element. It reads the "note"-property of the event-object to retrieve the MIDI-note played by the keyboard. This setup uses the webaudio-keyboard element provided by [[webaudio-controls|https://github.com/g200kg/webaudio-controls]].
If [[MIDI]] in is activated for the webaudio-keyboard, it will be passed into WebAudioXML as well.