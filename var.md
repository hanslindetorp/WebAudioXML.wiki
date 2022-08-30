The <var> element does not route or generate any audio signal. Instead it is used as a container and mapper of an external controller variable. Let's say you have a HTML-slider generating a value ranging from 0 to 100 and you want the slider to control different audio parameters differently. Then the <var> element is the solution.

The following code shows how a slider sets the variable "slider_value" and how two BiquadFilterNodes respond differently to the value by using two intermediate <var> elements with different mapping settings. Please note that all features mentioned in [[ParameterMapping]] regarding works for <var> elements as well as for any parameter element directly.


### HTML:
```HTML
<input type="range" value="0" min="0" max="100" data-waxml-target="$slider_value" />
```

### XML:
```XML
<?xml version="1.0" encoding="UTF-8"?>
<Audio version="1.0">

    <var name="slider_value" value="0"></var>
    <var name="eq_low" value="$slider_value" mapin="0,100" mapout="3,-12" convert="dB->power"></var>
    <var name="eq_high" value="$slider_value" mapin="0,100" mapout="-12,3" convert="dB->power"></var>

    <Chain id="EQ">
        <BiquadFilterNode type="lowshelf" frequency="300" gain="$eq_low"></BiquadFilterNode>
        <BiquadFilterNode type="highshelf" frequency="2000" gain="$eq_high"></BiquadFilterNode>
    </Chain>

</Audio>  
```