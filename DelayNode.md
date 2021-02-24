The DelayNode interface represents a delay-line; an AudioNode audio-processing module that causes a delay between the arrival of an input data and its propagation to the output.

### Attributes:
* delayTime (please note that you can specify "timeUnit" to seconds or milliseconds at any level of the structure.

### Example

```XML
<?xml version="1.0" encoding="UTF-8"?>
<Audio version="1.0" timeUnit="ms" interactionArea="#touchArea" gain="-10dB">

  <Chain>
    <AudioBufferSourceNode loop="true" src="loop.mp3" trig="pointer"></AudioBufferSourceNode>
    <Send output="#delay"></Send>
  </Chain>

  <DelayNode id="delay" delayTime="500"></DelayNode>
</Audio>
````



Read more: https://developer.mozilla.org/en-US/docs/Web/API/DelayNode