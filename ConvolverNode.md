The ConvolverNode interface is an AudioNode that performs a Linear Convolution on a given AudioBuffer, often used to achieve a reverb effect

### Attributes:
* src

### Example

```XML
<?xml version="1.0" encoding="UTF-8"?>
<Audio version="1.0" timeUnit="ms" interactionArea="#touchArea" gain="-10dB">
  <Chain>
    <AudioBufferSourceNode loop="true" src="loop.mp3" trig="pointer"></AudioBufferSourceNode>
    <ConvolverNode src="audio/fx/large-bottle-hall.wav"></ConvolverNode>
  </Chain>
</Audio>
````


Read more: https://developer.mozilla.org/en-US/docs/Web/API/ConvolverNode