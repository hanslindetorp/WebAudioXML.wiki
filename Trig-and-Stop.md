All objects in WebAudioXML that can be trigged and stopped can be controlled using the [[Javascript API]] or waxml-attributes (for HTML elements). The connection is specified with the attributes "trig" and "stop" and the names you specified will be accessible from both the [[Javascript API]] and the [[HTML attributes]]. 


The following audio objects can be started and stopped using the "trig" and "stop" attributes.

* [[AudioBufferSourceNode]]
* [[Envelope]]
* [[[AmbientAudio]]
* [[ObjectBasedAudio]]


ex: using CSS selector only (event will default to "pointerdown" and "pointerup":
```XML
<Envelope adsr="100 10 50 20" trig="#button1" stop="#button1" max="1" />
```

ex: specifying both CSS selector and event:
```XML
<Envelope adsr="100 10 50 20" trig="#button1, mouseenter" stop="#button1, mouseleave" max="1" />
```

When using a more complex CSS selector including a comma sign (e.g. to specify multiple elements), you need to use a semicolon to separate the CSS selector from the event:

```XML
<Envelope adsr="100 10 50 20" 
  start=".button, div -> a:first-child(); mouseenter" 
  stop=".button, div -> a:first-child(); mouseleave" max="1">
</Envelope>
```
