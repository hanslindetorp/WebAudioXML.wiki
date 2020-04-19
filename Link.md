The link element is used to dynamically link the data of several XML documents into one audio node tree. This allows for a modular way of building an audio application where any WebAudioXML document can be linked into another. There is no limit for the hierarchical depth of the links but there is a restriction that stops infinite recursive loops from happening. The href attribute specifies the path to an external XML file. If the href attribute is set to a valid CSS selector, an XML resource embedded into HTML is used instead of an external file.

One scenario could contain a main-webauid.xml-file specifying the overall structure with [[Synth]]s (that could be drum machines, samplers, FM-synths etc), Adaptive music playback systems (like [[iMusic|https://github.com/hanslindetorp/imusic]], [[Mixer]](s) and audio processor [[Chain]]s (simulating external effects). Theses separate objects can be defined in separate XML-scripts to offer a modular approach to developing an audio application.
It also makes it possible to share units of WebAudioXML code and integrate them in different projects. I.e. a complex FM-synthesis routing with multiple [[OscillatorNode|https://developer.mozilla.org/en-US/docs/Web/API/OscillatorNode]]s can be described in one document and a filter section controlled with [[Envelope]]s and variables in another. Both documents could be linked into a [[Voice]] element of a [[Synth]] element.

All files involved shall follow the mandatory structure for a WebAudioXML-file i.e. the [[Audio]] root-element needs to be present in each file:

```XML
<!-- main.webaudio.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<Audio version="1.0">
  <Link href="oscillator.xml"></Link>
</Audio>
```

```XML
<!-- oscillator.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<Audio version="1.0">
  <OscillatorNode></OscillatorNode>
</Audio>
```

