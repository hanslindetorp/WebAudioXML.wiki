https://developer.mozilla.org/en-US/docs/Web/API/ConvolverNode

### Attributes:
* src

### Example

```XML
<?xml version="1.0" encoding="UTF-8"?>
<Audio version="1.0" timeUnit="ms" interactionArea="#touchArea" gain="-10dB">
  <Chain>

    <OscillatorNode type="sawtooth"></OscillatorNode>
    <ConvolverNode src="audio/fx/large-bottle-hall.wav"></ConvolverNode>

  </Chain>
</Audio>
````


Read more: https://developer.mozilla.org/en-US/docs/Web/API/ConvolverNode