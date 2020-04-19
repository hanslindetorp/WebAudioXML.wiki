The mixer element mixes the output from all its child nodes to its output. It acts like a master fader in a traditional mixer and can sum all channels. It can also be a very little mixer, i.e. mixing the output from two oscillators in a synthesizer before they are passed into a filter. The mixer element is actually just a WebAudio [[GainNode|https://developer.mozilla.org/en-US/docs/Web/API/GainNode]] and can therefor have its gain-property set like this:

```XML
<?xml version="1.0" encoding="UTF-8"?>
<audio version="1.0" timeUnit="ms">
  <Mixer gain="-3dB">
    <OscillatorNode></OscillatorNode>
  </Mixer>
</audio>
```