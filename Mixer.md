The mixer element mixes the output from all its child elements to its output. It acts like a master fader in a traditional mixer and can sum all channels. It can also be a very little mixer, i.e. mixing the output from two oscillators in a synthesizer before they are passed into a filter. The mixer element is actually just a WebAudio [[GainNode|https://developer.mozilla.org/en-US/docs/Web/API/GainNode]] and can therefor have its gain-property set like this:

### Attributes:
* gain (0 - 1)
* crossfade (0 - 1)

The gain attribute controls the master volume of the mixer output. Like a master fader on a mixing console.
The crossfade attribute makes it possible to crossfade the volume between the child elements.



```XML
<?xml version="1.0" encoding="UTF-8"?>
<Audio version="1.0" timeUnit="ms">

  <Mixer gain="-3dB">
    <OscillatorNode frequency="440"></OscillatorNode>
    <OscillatorNode frequency="220"></OscillatorNode>
  </Mixer>

</Audio>
```
This example shows two oscillators mixed into one audio stream which is sent to the [[Audio]] elements main output. If you want to send the output of the mixer into another element before it's sent to the audio output, you need to use a [[Chain]] element.