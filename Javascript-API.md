There are some useful methods on the global webAudioXML object that can be useful. Please ask for more when you get ideas.

### Triggering
It's possible to start and stop Envelopes, GainNodes and Oscillators with an external call to webAudioXML. Use a valid CSS-selector to target the XML node:
```
webAudioXML.start(CSSselector);
webAudioXML.stop(CSSselector);
```


### Setting variables
Set a variable in the root of WebAudioXML. If any element is set to follow this variable, it will map and follow accordingly.
```javascript
webAudioXML.setVariable(variableName, value); 
```
Set a variable object anywhere in the configuration. This uses the querySelector function (see below) to target a specific variable object. If any element is set to follow this variable, it will map and follow accordingly.
```javascript
webAudioXML.querySelector(CCSselector).value = value;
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

### Plugins
If several WebAudio frameworks should cooperate in the same web page, they need to share the same context object. Currently [[iMusic|https://github.com/hanslindetorp/imusic]] is the only that can plugin and integrate into the WebAudioXML environment (and it does so automatically if WebAudioXML is loaded before iMusic loads) but there are plans to add support for more frameworks in the near future, including [[Tone.js|https://tonejs.github.io/]] and [[WebPD|https://github.com/sebpiq/WebPd]].

```javascript
// not yet available
// webAudioXML.registerPlugin(plugin);
``
