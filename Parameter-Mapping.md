One core feature of WebAudioXML is the syntax for specifying how external variables can be mapped to a specific parameter in WebAudioXML. The feature applies to user defined variable elements and native audio parameters alike. The mapping can be a very straight forward, linear transformation from an incoming range of the external variable to a target range that suits an audio parameter. This makes it possible to map incoming values between 0 and 100 to a parameter value between 100 and 100 (that might be useful for the frequency of a filter or an oscillator). In many cases the value needs to be transformed in a more complex way. E.g. the frequency value would benefit from an exponential increase rather than a linear and a MIDI note number (values between 0 and 127) needs to be converted to the frequency domain to make musically sense. On the way, the value might need to be snapped to a value in a list of steps to map interpolated values to an asymmetric pattern of values. All this can be done using the mapin, mapout, curve, steps and conv attributes as follows: 

### mapin
The "mapin" attribute typically contains two or more values (separated by comma, semicolon or space). The basic function is to specify one "min" value and one "max" value for the incoming variable. This is the foundation for the mapping process. Those two values are used to map the incoming variable to a "minOut" and "maxOut" value and to be interpolated for any value in between. If multiple values are used, it's possible to design a complex curve as the relationship between the incoming and outgoing value. 

### mapout
The mapout attribute typically contains the same number of values (separated by comma, semicolon or space) as the mapin attribute. In the simplest case there will be two mapin values and two mapout values. This maps the minIn to minOut and maxIn to maxOut and interpolates the values in between. 
If the mapout contains at least one string value (that is not referring to a numeric variable) the nearest mapout value will be used. This is useful for mapping an incoming numeric value to a string value that can be used for selecting waveforms, filter types etc. 

### curve
When the input value falls between two mapin values, the output value will be interpolated according to the relative distance to the nearest lower and nearest higher mapin value. The conversion is done linearly if not specified differently with the "curve" attribute. It can be specified with one or more (typically one less than the number of mapin values) to specify one curve for all interpolations or different curves for each interpolation. 

#### Note:
Multiple values MUST be separated by semicolon.

The following preset curves are available:

* linear (default)
* step
* easeInQuad (or just easeIn)
* easeOutQuad (or just easeOut)
* easeInOutQuad (or just easeInOut)
* easeInCubic
* easeOutCubic
* easeInOutCubic
* easeInQuart
* easeOutQuart
* easeInOutQuart
* easeInQuint
* easeOutQuint
* easeInOutQuint
* easeInSin
* easeOutSin
* easeInOutSin
* easeInElastic
* easeOutElastic
* easeInOutElastic

See graphical display of different easing functions: https://easings.net/

There is also a possibility to specify a custom javascript expression to define the curve. Please note that the incoming value shall be named "x" and can be a value between 0 and 1. The expression shall return a value between 0 and 1. The following example generates an exponential curve similar to the preset function "easeInQuad":

```XML
curve="Math.pow(x, 2)"
```

### steps
After the mapping process has taken place (meaning the value is now between the minimum and maximum mapout values) the value can be snapped to list of values (separated by comma, semicolon or space). It was originally created to snap a linear MIDI note value to a predefined scale but can be used to snap any value to a defined pattern. This is done by specifying a scale with comma or space separated numbers. The scale is repeated as a pattern between the minimum and maximum mapout values. The last number defines the modulus value for the pattern (e.g. the "octave" for a normal musical scale).

ex. 

* major scale: steps="0 2 4 5 7 9 11 12"
* minor scale: steps="0 2 3 5 7 8 10 12"
* diminished scale: steps="0 2 3"

In this example incoming values between 0 and 100 will be mapped to a value between 60 and 84 (useful MIDI note values) and then snapped to one of the following: 60, 62, 64, 65, 67, 69, 71, 72, 74, 75, 77, 79, 80, 82, 84

```XML
<var name="noteNr" follow="relX" mapin="0 100" mapout="60 84" steps="0 2 4 5 7 9 11 12"></var>
```

It's possible to define different steps for different map regions (e.g. one pattern between the first and second mapin values and another steps pattern between the second and third mapin values). For multiple steps you have to use a strict bracket and comma based syntax like this:

ex. multiple step patterns:

```XML
steps="[ [0, 2, 4, 5, 7, 9, 11, 12], [0, 2, 3, 5, 7, 8, 10, 12] ]"
```


### convert
After the value is mapped and (possibly) snapped to a value it might be converted to another value domain using the "convert" attribute. It is typically a preset conversion function like "MIDI->frequency", or "db->power" or it can be a custom javascript function where "x" is the mapped variable. This example is the equivalent to the preset "MIDI->frequency":

#### Note:
Multiple functions (for converting different input ranges differently) MUST be separated by semicolon (in order for the functions to be able to contain commas and spaces).

```XML
convert="440 * Math.pow(2, (x - 69) / 12)"
```

The output of the convert function is finally stored in the parameter or variable object. If the parameter is an audio parameter, the value will be set immediately.