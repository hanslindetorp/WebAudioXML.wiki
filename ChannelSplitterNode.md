The ChannelSplitterNode is useful if you want to split an audio stream with multiple channels (e.g. left and right) into separate chains of audio connections. Then create a ChannelSplitterNode element with one child element for each channel and set the output attribute to different targets for them.

The example below is a simple feature that just pans the sound towards right but shows the potential. The target nodes in the ChannelMergerNode could have been Chain elements containing a series of elements for processing the channels separate.


```XML
<Mixer>

  <Chain>
    <AudioBufferSourceNode src="audio.mp3" />
    <ChannelSplitterNode>
      <GainNode output="#left" />
      <GainNode output="#right" />
    </ChannelSplitterNode>
  </Chain>
  <ChannelMergerNode>
    <GainNode id="left gain="-9dB />
    <GainNode id="right gain="0dB />
  </ChannelMergerNode>
</Mixer>
```

Read more:
https://developer.mozilla.org/en-US/docs/Web/API/ChannelSplitterNode