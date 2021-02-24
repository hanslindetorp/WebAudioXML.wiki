The GainNode interface represents a change in volume. It is an AudioNode audio-processing module that causes a given gain to be applied to the input data before its propagation to the output. The gain is a unitless value, changing with time, that is multiplied to each corresponding sample of all input channels. In WebAudioXML, gain can also be set using decibel values. In addition to adding a GainNode element to the audio signal flow, there is always a GainNode added to the Audio, Mixer, Gain and Synth elements in WebAudioXML. 

### Attributes:
* gain

### Example

```XML
<?xml version="1.0" encoding="UTF-8"?>
<Audio version="1.0" timeUnit="ms" interactionArea="#touchArea" gain="-10dB">
  <Chain>
    <AudioBufferSourceNode loop="true" src="loop.mp3" trig="pointer"></AudioBufferSourceNode>
    <GainNode gain="-3dB"></GainNode>
  </Chain>
</Audio>
````


Read more: https://developer.mozilla.org/en-US/docs/Web/API/GainNode