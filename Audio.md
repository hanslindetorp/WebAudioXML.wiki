The audio element is the mandatory root element of any WebAudioXML document. It acts as a main output connector and has its own WebAudio GainNode that controls the overall volume for all outputs. The audio element is also a good place to define general settings like "timeunit". If i.e. set to "ms" all child nodes will use milliseconds as unit for specifying time (applies to DelayNode and Envelopes).
The output from all child nodes within an audio element are mixed into the master output. It acts as a master [[Mixer]] element.

This example sets the master volume to -6dB and make all child nodes refer to time using milliseconds.
```XML
<Audio version="1.0" gain="-10dB" timeUnit="ms">
...
</Audio>
```