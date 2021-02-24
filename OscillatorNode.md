The OscillatorNode interface represents a periodic waveform, such as a sine wave. It is an AudioScheduledSourceNode audio-processing module that causes a specified frequency of a given wave to be created—in effect, a constant tone. If the attribute "type" is set to a valid PeriodicWaveTable json-file it can playback any periodic wavetable. 

### Attributes:
* detune
* frequency
* type

### Example

```XML
<?xml version="1.0" encoding="UTF-8"?>
<Audio version="1.0" timeUnit="ms" interactionArea="#touchArea" gain="-10dB">
  <OscillatorNode type="sawtooth">
    <frequency follow="y" map="0 100 36 60 MIDI" steps="0 2 3 5 7 8 10 12"></frequency>
  </OscillatorNode>
</Audio>
````


https://developer.mozilla.org/en-US/docs/Web/API/OscillatorNode