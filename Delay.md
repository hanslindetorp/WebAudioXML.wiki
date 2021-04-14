All interactions including [[Start and Stop]], [[Follow]] and trig can be delayed. The idea is to let different parameter respond to the same input event or variable but with different delay values to create interesting results.

In this example, the pointer (down and up) will trigger the envelope 500ms after the event occurs:

```XML
<Envelope adsr="100 10 50 20" trig="pointer" delay="500" max="1"></Envelope>
```