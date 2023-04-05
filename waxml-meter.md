The <waxml-meter> Custom Element provides tools for building visual displays for showing audio data. It can be set to one of three modes; loudness-meter, oscilloscope and FFT. 

### Attributes (for all three types):

* type
* width
* height
* input
* fftSize
* minDecibels
* maxDecibels


## Loudness
<img src="https://raw.githubusercontent.com/hanslindetorp/WebAudioXML/master/wiki/img/loudness.png" title="Loudness meter" width="400" height="auto" />

### Attributes:
* timeFrame
* segments: comma-separated values e.g. "60,20,20" (ratio between colored segments)
* colors: comma-separated list of CSS color values for the different segments. e.g. "green, yellow, #f00"

## Oscilloscope

<img src="https://raw.githubusercontent.com/hanslindetorp/WebAudioXML/master/wiki/img/oscilloscope.png" title="Loudness meter" width="400" height="auto" />

### Attributes:
* colors: comma-separated list of CSS color values for the zero-line and the waveform e.g. "#ccc, yellow"

## FFT
<img src="https://raw.githubusercontent.com/hanslindetorp/WebAudioXML/master/wiki/img/fft.png" title="Loudness meter" width="400" height="auto" />


### Attributes:
* minFrequency: lowest frequency to display
* maxFrequency: highest frequency to display
* colors: comma-separated list of CSS color values for the different amplitudes
