This feature is available only in secure contexts (HTTPS), in some or all supporting browsers. The feature is semi-implemented in WebAudioXML. The signal routing works but the event triggering and parameter forwarding is not running yet. 

The AudioWorklet interface of the Web Audio API is used to supply custom audio processing scripts that execute in a separate thread to provide very low latency audio processing. The worklet's code is run in the AudioWorkletGlobalScope global execution context, using a separate Web Audio thread which is shared by the worklet and other audio nodes.

The source attribute points to an external javascript file controlling the audio rendering:

### Attributes:
* src

### Example

WebAudioXML configuration:

```XML
<?xml version="1.0" encoding="UTF-8"?>
<Audio version="1.0" timeUnit="ms" interactionArea="#touchArea" gain="-10dB">
  <AudioWorkletNode src="white-noise-processor.js"></AudioWorkletNode>
</Audio>
````

Javascript file:
 
```javascript
class WhiteNoiseProcessor extends AudioWorkletProcessor {
  process (inputs, outputs, parameters) {
    const output = outputs[0]
    output.forEach(channel => {
      for (let i = 0; i < channel.length; i++) {
        channel[i] = Math.random() * 2 - 1
      }
    })
    return true
  }
}

registerProcessor('white-noise-processor', WhiteNoiseProcessor);
```

Read more: https://developer.mozilla.org/en-US/docs/Web/API/AudioWorkletNode