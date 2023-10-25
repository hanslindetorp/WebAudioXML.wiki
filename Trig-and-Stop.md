All objects in WebAudioXML that can be trigged and stopped can be controlled using the [[Javascript API]] or waxml-attributes (for HTML elements). The connection is specified with the attributes "trig" and "stop" and the names you specified will be accessible from both the [[Javascript API]] and the [[HTML attributes]]. 


The following audio objects can be started and stopped using the "trig" and "stop" attributes.

* [[AudioBufferSourceNode]]
* [[Envelope]]
* [[AmbientAudio]]
* [[ObjectBasedAudio]]

This example shows how to connect the pointerdown and pointerup events in HTML to start and stop an envelope:

#### HTML
```HTML
<button id="btn1" data-waxml-pointerdown-trig="env_start" data-waxml-pointerup-trig="env_stop">Trig Envelope</button>
````

#### XML
```XML
<Envelope adsr="100 10 50 20" trig="env_start" stop="env_stop" max="1" />
```

or if you want to control WAXML from Javascript:

```javascript

document.querySelector("#btn1").addEventListener("pointerdown", e => {
  waxml.trig("env_start");
});
document.querySelector("#btn1").addEventListener("pointerup", e => {
  waxml.trig("env_stop");
});
```

### Delay
If you want to delay the triggering or the stopping for a certain element, you can specify the delay attribute. This makes it possible to use one trigger from javascript (or HTML attributes) but delay the responding action for different elements differently.

In this example, the event will trigger the envelope 500ms after the event occurs:

```XML
<Envelope adsr="100 10 50 20" trig="env_start" delay="500" max="1" />
```
