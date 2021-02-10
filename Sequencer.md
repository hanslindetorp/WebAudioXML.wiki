There is a very rudimentary event sequencer build into WebAudioXML. It's available through a javascript API with a set of methods for interaction:

Method | Description 
------ | ----------- 
webAudioXML.lastGesture.play()|Replays the last gesture
webAudioXML.addSequence(events, [name])|Adds an eventList in JSON-format to WebAudioXML
webAudioXML.getSequence([name])|Returns the stored Sequence Object
webAudioXML.play()|Plays stored sequence
webAudioXML.copyLastGesture()|Returns a Sequence Object with the events for last Pointer swipe

Notes:
If name is not specified for addSequence() and getSequence() a default name will be used.
Events is a JSON formatted Array with Objects using the following structure:

```javascript
[
  {
    "time": 0,
    "name": "pointerdown",
    "value": {
      "relX": 19.01787589919923,
      "relY": 12.153378190665409
    }
  },
  {
    "time": 132,
    "name": "pointermove",
    "value": {
      "relX": 19.03660115783059,
      "relY": 12.153378190665409
    }
  },
  {
    "time": 315,
    "name": "pointerup",
    "value": {
      "relX": 26.941780866754268,
      "relY": 22.948997760641163
    }
  }
]
```