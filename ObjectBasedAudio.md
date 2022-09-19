ObjectBasedAudio is an element that simplifies the implementation of 3D-audio objects. It let you use an audio file as the source or you can send the output from any other element into this element. It inherits all attributes from the [[PannerNode]] and [[AudioBufferSourceNode]] and let you specify a convolution file for making the acoustics more "real".


### Attributes:
* src
* loop
* loopStart
* loopEnd
* trig
* release
* playbackRate
* gain


* coneInnerAngle
* coneOuterAngle
* coneOuterGain
* distanceModel
* maxDistance
* orientationX
* orientationY
* orientationZ
* panningModel
* positionX
* positionY
* positionZ
* refDistance
* rolloffFactor

* convolution
* convolutionGain

### Example

```XML
<?xml version="1.0" encoding="UTF-8"?>
<Audio version="1.0">

    <ObjectBasedAudio 
        id="sound1" ¨
        src="audio/dr1.mp3" 
        gain="-3dB"
        positionX="10" 
        positionZ="-10"
        convolution="audio/convolution1.mp3"
        convolutionGain="+3dB"
    ></ObjectBasedAudio>

</Audio>
````


Read more:
https://developer.mozilla.org/en-US/docs/Web/API/AudioBufferSourceNode
https://developer.mozilla.org/en-US/docs/Web/API/PannerNode