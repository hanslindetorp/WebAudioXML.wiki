The mixer element mixes the output from all its child elements to its output. It acts like a master fader in a traditional mixer and can sum all channels. It can also be a very little mixer, i.e. mixing the output from two oscillators in a synthesizer before they are passed into a filter. The mixer element is actually just a WebAudio [[GainNode|https://developer.mozilla.org/en-US/docs/Web/API/GainNode]] and can therefor have its gain-property set like this:

### Attributes:
* gain (0 - 1 or a decibel value)
* mix (0 - 1)
* crossFadeRange (0 - 1)

The gain attribute controls the master volume of the mixer output. Like a master fader on a mixing console.
The mix attribute makes it possible to crossfade the volume between the child elements.
crossFadeRange controls how the child elements should blend if controlled with the mix attribute. 0 means that they are not blended at all. 1 means that the crossfade spans all the way from the peak of the child to the left to the peak of the child to the right of the current value of the mix attribute.


The following example shows three oscillators mixed into one audio stream. Initially, you will only hear the 220Hz sinewave, but changing the mix attribute to 0 will cause the 440Hz sinewave to be audible. Similarly, if set to 1, the 110Hz sinewave will be heard. A value between 0 and 0.5 will cause the first and second child to blend and the time it takes for the crossFade to perform will be controlled by the transitionTime attribute.

```XML
<?xml version="1.0" encoding="UTF-8"?>
<Audio version="1.0" timeUnit="ms">

  <Mixer gain="-6dB" mix="0.5" crossFadeRange="1" transitionTime="200">
    <OscillatorNode frequency="440"></OscillatorNode>
    <OscillatorNode frequency="220"></OscillatorNode>
    <OscillatorNode frequency="110"></OscillatorNode>
  </Mixer>

</Audio>
```



```XML
<?xml version="1.0" encoding="UTF-8"?>
<Audio version="1.0" timeUnit="ms">

  <Mixer gain="-6dB">
    <OscillatorNode frequency="440"></OscillatorNode>
    <OscillatorNode frequency="220"></OscillatorNode>
    <OscillatorNode frequency="110"></OscillatorNode>
  </Mixer>

</Audio>
```