The AmbientAudio element simplifies the implementation of background sounds. It loads a sound file and takes care of smooth crossfading. The sound file itself should not have any fade-ins our fade-outs to work well. To make the loop perfect, please allow for some overlapping. 1s is default, but it can be set with the attribute "crossFade" and is expressed in seconds or milliseconds depending on the value set by "timeUnit" (default is seconds). It inherits attributes from the [[AudioBufferSourceNode]].



### Attributes:
* src
* loop
* loopStart
* loopEnd
* trig
* release
* playbackRate

* crossFade

### Example

```XML
<?xml version="1.0" encoding="UTF-8"?>
<Audio version="1.0" timeUnit="ms">

    <AmbientAudio id="ambience1" src="audio/ambience1.mp3" crossFade="2000"></AmbientAudio>

</Audio>
````


Read more:
https://developer.mozilla.org/en-US/docs/Web/API/AudioBufferSourceNode