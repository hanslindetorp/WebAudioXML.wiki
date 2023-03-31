The BiquadFilterNode interface represents a simple low-order filter. It is an AudioNode that can represent different kinds of filters, tone control devices, and graphic equalizers.


### Attributes:
* detune
* frequency
* gain
* Q
* type

### Example
The code assumes that [[Javascript API]] or a HTML element with a waxml attribute sets the variable "cutoff"

```XML
<?xml version="1.0" encoding="UTF-8"?>
<Audio version="1.0" timeUnit="ms" interactionArea="#touchArea" gain="-10dB">

  <var name="cutoff" default="0" mapin="0,1" mapout="20,5000" curve="3" />
  <Chain>

    <OscillatorNode type="sawtooth" />

    <BiquadFilterNode type="lowpass" frequency="" />
      <frequency follow="relY" map="0 100 20 5000 3"></frequency>
    </BiquadFilterNode>

  </Chain>
</Audio>
````

In order to make useful mappings between an interaction variable and an audio parameter it's important to understand the concept with the [[var]]-element and the ideas behind [[ParameterMapping]].

Read more: https://developer.mozilla.org/en-US/docs/Web/API/BiquadFilterNode