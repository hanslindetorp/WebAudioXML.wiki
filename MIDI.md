There are predefined events and variables for MIDI-messages received by Web Midi API. 

## Events
Events can trigger Envelopes, AudioBufferSourceNodes, AmbientAudio and ObjectBasedAudio.

i.e.
```XML
MIDI:NoteOn
MIDI:NoteOn:[ch]
MIDI:NoteOn:[ch]:[keyNum]
MIDI:NoteOn:[ch]:[keyNum]:[vel]
```

All other MIDI messages can be used to trigger events in a similar style, like:

```XML
MIDI:NoteOff
MIDI:ControlChange
MIDI:PitchBend
```

This example shows how an [[envelope|Envelope]] can be triggered via noteOn and stopped via noteOff. Please note that Envelopes has a "mono mode" that allows it to not retrigger if MIDI notes are played legato.

```XML
    <Envelope name="env1" start="MIDI:NoteOn" stop="MIDI:NoteOff" ADSR="0,1000,20,200" max="1000" mode="mono"/>
```

## Variables
MIDI messages can also set the value of [[var|variables]] by using the ''trig'' attribute. This example shows a variable that picks up the incoming MIDI keyNum (other options are "channel" and "velocity" for notes and "value" for ControlChange and pitchBend. Please note that the value for velocity, ControlChange and PitchBend are floats between 0-1 (and not 7-bit MIDI values).

```XML
    <var name="f" trig="MIDI:NoteOn" value="keyNum" convert="MIDI->frequency" />
````

MIDI events can also be displayed by using the HTML CustomElement [[waxml-midi-controller]] and the ''midiIn'' attribute.