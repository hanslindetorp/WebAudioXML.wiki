The AudioBufferSourceNode lets you buffer and playback an audio file.


### Attributes:
* src
* loop
* loopStart
* loopEnd
* trig
* release
* playbackRate

### Example

```XML
<?xml version="1.0" encoding="UTF-8"?>
<Audio version="1.0" timeUnit="ms" interactionArea="#touchArea" gain="-10dB">
  <Chain>
    <AudioBufferSourceNode loop="true" src="audio/dr1.mp3" trig="pointer" loopStart="0" loopEnd="5050">
      <playbackRate value="1" follow="relX" map="0, 100, -2, 2"></playbackRate>
    </AudioBufferSourceNode>
  </Chain>
</Audio>
````


Read more: https://developer.mozilla.org/en-US/docs/Web/API/AudioBufferSourceNode