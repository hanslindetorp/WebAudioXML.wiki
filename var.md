The &lt;var&gt; element does not route or generate any audio signal. Instead it is used as a container and mapper of an external controller variable. Let's say you have a HTML-slider generating a value ranging from 0 to 100 and you want the slider to control different audio parameters differently. Then the &lt;var&gt; element is the solution.

The following code shows how a slider sets the variable "slider_value" and how two BiquadFilterNodes respond differently to the value by using two intermediate &lt;var&gt; elements with different mapping settings. Please read more about the possibilities here: [[Parameter Mapping]].

The following example shows how to use a single slider to fade between extra bass and less treble (by moving the slider to the left) or extra treble and less bass (by moving the slider to the right).

### HTML:
```HTML
<input type="range" value="0" min="0" max="100" data-waxml-input-set="$slider_value=this.value" />
```

### XML:
```XML
<?xml version="1.0" encoding="UTF-8"?>
<Audio version="1.0">

    <var name="slider_value" value="0"></var>
    <var name="eq_low" value="$slider_value" mapin="0,100" mapout="3,-12" convert="dB->power"></var>
    <var name="eq_high" value="$slider_value" mapin="0,100" mapout="-12,3" convert="dB->power"></var>

    <Chain id="EQ">
        <BiquadFilterNode type="lowshelf" frequency="300" gain="$eq_low" />
        <BiquadFilterNode type="highshelf" frequency="2000" gain="$eq_high" />
    </Chain>

</Audio>  
```

Please read more about the possibilities with the var object here: [[Parameter Mapping]].