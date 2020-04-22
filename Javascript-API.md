There are some useful methods on the global webAudioXML object that can be useful. Please ask for more when you get ideas.

### Triggering
It's possible to start and stop Envelopes, GainNodes and Oscillators with an external call to webAudioXML. Use a valid CSS-selector to target the XML node:
```
webAudioXML.start(CSSselector);
webAudioXML.stop(CSSselector);
```

### Sequencer
```javascript
// returns the first node matching the CCS-selector string
let audioNode = webAudioXML.querySelector(CCSselector)
webAudioXML.addSequence(events, [name]) - Adds an eventList in JSON-format to WebAudioXML
webAudioXML.getSequence([name]) - Returns the stored Sequence Object
webAudioXML.play() - Plays stored sequence
webAudioXML.copyLastGesture() - Returns a Sequence Object with the events for last Pointer swipe
```


### Retrieving WebAudioNodes
```javascript
// returns the first node matching the CCS-selector string
let audioNode = webAudioXML.querySelector(CCSselector)
```

### Other calls
```javascript
webAudioXML.setVariable(variableName, value); // if any Element is set to follow, it will.
webAudioXML.registerPlugin(plugin); There is a plug-in structure on its was.

``
