The BiquadFilterNode interface represents a simple low-order filter. It is an AudioNode that can represent different kinds of filters, tone control devices, and graphic equalizers.


### Attributes:
* detune
* frequency
* gain
* Q
* type

### Example

```XML
<?xml version="1.0" encoding="UTF-8"?>
<Audio version="1.0" timeUnit="ms" interactionArea="#touchArea" gain="-10dB">
  <Chain>

    <OscillatorNode type="sawtooth"></OscillatorNode>

    <BiquadFilterNode type="lowpass">
      <frequency follow="relY" map="0 100 20 5000 3"></frequency>
    </BiquadFilterNode>

  </Chain>
</Audio>
````


Read more: https://developer.mozilla.org/en-US/docs/Web/API/BiquadFilterNode