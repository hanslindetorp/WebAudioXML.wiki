All objects in WebAudioXML that can be started and stopped can be connected to interaction events captured from any HTML-element. They are specified with the attributes "start" and "stop". The value is the CSS selector for the element(s) you want to to use to trig the audio objects. The default event for the start action is "pointerdown" and for the stop action, it's "pointerup". By specifying two (comma separated) values it's possible to use any event connected to that HTML-element.

The following audio objects can be started and stopped using the "start" and "stop" attributes.

* [[AudioBufferSourceNode]]
* [[Envelope]]

ex: using CSS selector only (event will default to "pointerdown" and "pointerup":
```XML
<Envelope adsr="100 10 50 20" start="#button1" stop="#button1" max="1"></Envelope>
```

ex: specifying both CSS selector and event:
```XML
<Envelope adsr="100 10 50 20" start="#button1, mouseenter" stop="#button1, mouseleave" max="1"></Envelope>
```

When using a more complex CSS selector including a comma sign (e.g. to specify multiple elements), you need to use a semicolon to separate the CSS selector from the event:

```XML
<Envelope adsr="100 10 50 20" 
  start=".button, div -> a:first-child(); mouseenter" 
  stop=".button, div -> a:first-child(); mouseleave" max="1">
</Envelope>
```
